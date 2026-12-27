# Sicheng Zuo

**AI Solutions & Workflow Automation** · [LinkedIn](https://www.linkedin.com/in/sicheng-zuo-ab960a348/)

I build workflows that connect Python services, APIs and the tools people already use. My master's research explores a related question for AI systems: when the evidence is uncertain, what should the model check next?

## Selected work

### [Automating listing alerts](https://github.com/owlandauk/berlin-housing-monitor)

Checking multiple listings by hand makes it easy to miss updates. I built a scheduled n8n workflow that collects Berlin housing listings with Python, records them in Google Sheets and sends email alerts for new listings.

The JavaScript step converts scraper output into one record per listing, with a price, location, source link and timestamp. The same pattern applies to monitoring supplier updates or routing new leads.

[Python scraper](https://github.com/owlandauk/berlin-housing-monitor/blob/main/scripts/run_spider.py) · [n8n transformation](https://github.com/owlandauk/berlin-housing-monitor/blob/main/transform_data.js) · [Docker setup](https://github.com/owlandauk/berlin-housing-monitor/blob/main/docker-compose.yml)

### [Choosing what an AI agent should verify next](https://github.com/owlandauk/Multi-agent-MLLM-geolocation)

For my master's thesis, I extended GeoBayes to locate images using multimodal models. The pipeline estimates how consistently a model scores each visual clue, combines conflicting evidence and selects the next verification step. I evaluate predictions on YFCC4K by measuring how often they fall within different distances of the true location.

[Agent pipeline](https://github.com/owlandauk/Multi-agent-MLLM-geolocation/blob/main/geo_pipeline/pipeline.py) · [Evaluation](https://github.com/owlandauk/Multi-agent-MLLM-geolocation/blob/main/geo_pipeline/evaluate.py) · [Scoring tests](https://github.com/owlandauk/Multi-agent-MLLM-geolocation/blob/main/tests/test_sl_support_scores.py)

### [Making an external API easier to use](https://github.com/owlandauk/REST_API_BERLIN_WEATHER)

I built a Flask endpoint that returns hourly Berlin temperatures as JSON. It caches Open-Meteo responses for one hour and retries failed requests up to five times with backoff.

[Flask endpoint and retry logic](https://github.com/owlandauk/REST_API_BERLIN_WEATHER/blob/main/app.py)

## More work

- [Data integration with pandas](https://github.com/owlandauk/Datacamp-Data-engineering-certification/blob/main/merge_all_data.py) — Clean and merge four CSV sources into a single dataset.
- [Sensor forecast dashboard](https://github.com/owlandauk/Cloud-based-Environmental-Monitoring-) — Compare six-hour forecasts with historical Home Assistant readings.
