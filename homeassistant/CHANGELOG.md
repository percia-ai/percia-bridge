# Changelog

## 0.2.2
- Follows Percia when it moves a camera to another media relay: the current publish address is requested each time a stream starts.
- New icon and logo.

## 0.2.1
- Fix: connects to `https://playground.percia.ai`. A saved `https://percia.ai` address is replaced automatically.

## 0.2.0
- Uses Percia's camera-push API: cameras are registered idempotently (restarts and re-adds never duplicate), tokens can be rotated.
- Clearer errors, exponential reconnect with jitter.

## 0.1.0
- First release: pick Home Assistant cameras to send to Percia.
