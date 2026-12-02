"""BishungSat daily job.

Pulls fresh RADD forest-disturbance alerts (Sentinel-1 radar) from Earth Engine,
turns each alert patch into a case with a recommended action, and writes
docs/data/alerts.json for the website.
"""
import datetime as dt
import hashlib
import json
import os

# ---------------- SETTINGS (edit here) ----------------
PILOT_NAME = "Oban area, Cross River National Park (approximate box)"
PILOT_BOX = [8.3, 5.2, 8.9, 5.7]   # west, south, east, north (degrees)
WINDOW_DAYS = 30                    # how far back to look for alerts
MIN_HA = 0.5                        # ignore patches smaller than this
MAX_CASES = 150                     # keep the biggest patches only
DEFAULT_BIOMASS_T_HA = 150          # used only if the biomass map has no value
URGENT_HA = 2                       # inside a protected area and at least this big = URGENT
HIGH_HA = 10                        # any patch at least this big = HIGH
CARBON_FRACTION = 0.47
CO2_RATIO = 3.67
OUT_FILE = "docs/data/alerts.json"
# -------------------------------------------------------

ORDER = {"URGENT": 0, "HIGH": 1, "ROUTINE": 2, "MONITOR": 3}

ACTIONS = {
    "URGENT": [
        "Notify the park or reserve authority now, with the coordinates and date.",
        "Request a field inspection as soon as possible (target: within 7 days).",
        "Send the notice letter and keep the evidence pack with the case record.",
        "Re-check the site on the next radar update (about 6 to 12 days) to see if clearing is growing.",
    ],
    "HIGH": [
        "Send the case to the state forestry office and ask for a site visit.",
        "Ask local contacts or the community to confirm what is happening on the ground.",
        "After the visit, send the FOI request asking what monitoring and enforcement followed.",
        "Re-check the site on the next radar update.",
    ],
    "ROUTINE": [
        "Share the coordinates with the local forest officer to verify.",
        "Ask community contacts whether this is known farming or permitted work.",
        "Re-check on the next radar update. Escalate if the patch grows.",
    ],
    "MONITOR": [
        "Do not act yet. This alert is low confidence and may be rejected.",
        "Radar confirms or rejects alerts within about 90 days. Re-check at each update.",
    ],
}


def yydoy(d):
    return (d.year % 100) * 1000 + d.timetuple().tm_yday


def from_yydoy(v):
    v = int(round(v))
    return dt.date(2000 + v // 1000, 1, 1) + dt.timedelta(days=v % 1000 - 1)


def priority(ha, inside, confidence):
    if inside != "no" and ha >= URGENT_HA:
        return "URGENT"
    if inside != "no" or ha >= HIGH_HA:
        return "HIGH"
    if confidence == "High":
        return "ROUTINE"
    return "MONITOR"


def process(features, today):
    cases = []
    for f in features:
        p = f["properties"]
        ha = round(float(p["area_ha"]), 2)
        lon, lat = float(p["lon"]), float(p["lat"])

        conf = "High" if (p.get("confirmed") or 0) >= 0.5 else "Low"
        prot = p.get("prot") or 0
        inside = "yes" if prot >= 0.5 else ("partly" if prot > 0 else "no")
        fire = (p.get("fire_max") or 0) > 0

        biomass = p.get("agb")
        assumed = not biomass
        biomass_used = float(biomass) if biomass else DEFAULT_BIOMASS_T_HA
        co2e = round(ha * biomass_used * CARBON_FRACTION * CO2_RATIO, 1)

        if fire:
            cause = "Fire detected within 1.5 km in the last 30 days. Check whether burning explains the loss."
        else:
            cause = "Not determined. No fire nearby. Needs an imagery or field check (farming, logging, road or other)."

        pr = priority(ha, inside, conf)
        actions = list(ACTIONS[pr])
        if fire:
            actions.insert(0, "Fire was detected nearby. Check if burning is the cause before any enforcement step.")

        case_id = "BS-" + hashlib.sha1(f"{lon:.4f},{lat:.4f}".encode()).hexdigest()[:6].upper()
        last = from_yydoy(p["last_date"]).isoformat() if p.get("last_date") else None

        core = {
            "id": case_id, "lat": round(lat, 5), "lon": round(lon, 5),
            "last_alert_date": last, "area_ha": ha, "confidence": conf,
            "protected_area": inside, "fire_nearby": fire,
            "biomass_t_ha": round(biomass_used, 1), "biomass_assumed": assumed,
            "co2e_t": co2e,
        }
        core["evidence_sha256"] = hashlib.sha256(
            json.dumps(core, sort_keys=True).encode()
        ).hexdigest()
        core.update({
            "cause": cause, "priority": pr, "actions": actions,
            "geometry": f["geometry"],
        })
        cases.append(core)

    cases.sort(key=lambda c: (ORDER[c["priority"]], -c["area_ha"]))
    return cases


def summarize(cases):
    s = {"total": len(cases), "total_ha": round(sum(c["area_ha"] for c in cases), 1),
         "total_co2e_t": round(sum(c["co2e_t"] for c in cases), 1)}
    for k in ORDER:
        s[k.lower()] = sum(1 for c in cases if c["priority"] == k)
    return s


def main():
    import ee

    key = os.environ["EE_KEY"]
    creds = ee.ServiceAccountCredentials(json.loads(key)["client_email"], key_data=key)
    ee.Initialize(creds, project=os.environ["EE_PROJECT"])

    today = dt.date.today()
    start = today - dt.timedelta(days=WINDOW_DAYS)
    aoi = ee.Geometry.Rectangle(PILOT_BOX)

    # Latest RADD alert layer for Africa
    radd = ee.ImageCollection("projects/radar-wur/raddalert/v1").filterMetadata(
        "geography", "equals", "africa")
    latest = ee.Image(radd.filterMetadata("layer", "contains", "alert")
                      .sort("system:time_end", False).first())
    baseline = ee.Image(radd.filterMetadata("layer", "contains", "forest_baseline").first())
    alert = latest.select("Alert")
    date = latest.select("Date")

    # Alerts (low or high confidence) from the last WINDOW_DAYS days
    recent = alert.gte(2).And(date.gte(yydoy(start))).selfMask().rename("m")
    vec = recent.reduceToVectors(
        geometry=aoi, scale=10, geometryType="polygon", eightConnected=True,
        maxPixels=1e10, tileScale=4)
    vec = vec.map(lambda f: f.set("area_ha", f.geometry().area(1).divide(10000)))
    vec = vec.filter(ee.Filter.gte("area_ha", MIN_HA)).sort("area_ha", False).limit(MAX_CASES)

    def add(fc, img, reducer, scale, key_name, out):
        res = img.reduceRegions(collection=fc, reducer=reducer, scale=scale, tileScale=4)
        return res.map(lambda f: f.set(out, f.get(key_name)))

    vec = add(vec, date.rename("d"), ee.Reducer.max(), 10, "max", "last_date")
    vec = add(vec, alert.eq(3).rename("c"), ee.Reducer.mean(), 10, "mean", "confirmed")
    wdpa = ee.FeatureCollection("WCMC/WDPA/current/polygons").filterBounds(aoi)
    prot = ee.Image(0).paint(wdpa, 1).rename("p")
    vec = add(vec, prot, ee.Reducer.mean(), 10, "mean", "prot")
    biomass = ee.Image("NASA/ORNL/biomass_carbon_density/v1").select("agb").rename("b")
    vec = add(vec, biomass, ee.Reducer.mean(), 300, "mean", "agb")

    firms = (ee.ImageCollection("FIRMS")
             .filterDate(start.isoformat(), (today + dt.timedelta(days=1)).isoformat())
             .select("T21").max().rename("fire"))

    def fire(f):
        v = firms.reduceRegion(reducer=ee.Reducer.max(), geometry=f.geometry().buffer(1500),
                               scale=1000).get("fire")
        return f.set("fire_max", v)

    vec = vec.map(fire)

    def finish(f):
        c = f.geometry().centroid(10).coordinates()
        return ee.Feature(f.geometry().simplify(15), {
            "area_ha": f.get("area_ha"), "last_date": f.get("last_date"),
            "confirmed": f.get("confirmed"), "prot": f.get("prot"), "agb": f.get("agb"),
            "fire_max": f.get("fire_max"), "lon": c.get(0), "lat": c.get(1)})

    out_fc = vec.map(finish)

    info = ee.Dictionary({
        "cover": baseline.select(0).reduceRegion(
            ee.Reducer.count(), aoi, 100, maxPixels=1e9).values().get(0),
        "last": date.updateMask(alert.gte(2)).reduceRegion(
            ee.Reducer.max(), aoi, 100, maxPixels=1e9).get("Date"),
    }).getInfo()
    feats = out_fc.getInfo()["features"]

    cases = process(feats, today)
    if not info.get("cover"):
        note = "No RADD forest baseline was found in this area, so alerts may not cover it."
    elif not cases:
        note = "No alerts of 0.5 ha or more in the last %d days." % WINDOW_DAYS
    else:
        note = "OK"

    data = {
        "generated_utc": dt.datetime.utcnow().replace(microsecond=0).isoformat() + "Z",
        "window_days": WINDOW_DAYS,
        "window_start": start.isoformat(),
        "aoi": {"name": PILOT_NAME, "bbox": PILOT_BOX},
        "status": {
            "note": note,
            "latest_alert_in_area": from_yydoy(info["last"]).isoformat() if info.get("last") else None,
        },
        "settings": {"min_ha": MIN_HA, "urgent_ha": URGENT_HA, "high_ha": HIGH_HA,
                     "default_biomass_t_ha": DEFAULT_BIOMASS_T_HA},
        "sources": [
            "RADD forest disturbance alerts (Sentinel-1), projects/radar-wur/raddalert/v1",
            "WDPA protected areas, WCMC/WDPA/current/polygons",
            "NASA FIRMS active fires, FIRMS",
            "Above-ground biomass, NASA/ORNL/biomass_carbon_density/v1",
        ],
        "summary": summarize(cases),
        "cases": cases,
    }
    os.makedirs(os.path.dirname(OUT_FILE), exist_ok=True)
    with open(OUT_FILE, "w") as fh:
        json.dump(data, fh, separators=(",", ":"))
    print("Wrote", OUT_FILE, "with", len(cases), "cases. Note:", note)


if __name__ == "__main__":
    main()
