
## 📦 1. Hardware Testing
- [ ] Power supply test for each Raspberry Pi
- [ ] Camera Module test (image capture, video stream)
- [ ] Coral USB Accelerator test
- [ ] Ethernet connectivity test (switch + cables)
- [ ] SD card health and speed test

## 💻 2. Software Setup Testing
- [ ] OS boot and headless SSH access
- [ ] Docker installation test
- [ ] k3s cluster setup and node registration
- [ ] Sample pod deployment test (e.g., Nginx)
- [ ] YOLO detection script test run

## 📷 3. Detection Pipeline Testing
- [ ] Generate image + metadata from detection script
- [ ] Image compression validation
- [ ] Script auto-execution on boot or trigger

## 📡 4. Communication Testing
- [ ] Image transfer from sensor node to master node
- [ ] Metadata transfer and format validation
- [ ] Internal service communication (API)

## 🗃️ 5. Storage & Database Testing
- [ ] Upload image to MinIO and verify via S3 API
- [ ] Store metadata in PostgreSQL and verify
- [ ] Data integrity check (hash validation)

## 🧪 6. Backend Testing
- [ ] End-to-end ingestion of image + metadata
- [ ] Event trigger logic for Telegram notification
- [ ] API documentation accessible (e.g., Swagger UI)

## 🖥️ 7. Frontend Testing
- [ ] Frontend deployed via Docker in k3s
- [ ] Logs display correctly in the UI
- [ ] Image + metadata preview functional
- [ ] Map displays event pins accurately
- [ ] Sync with backend (live data updates)

## 📲 8. Telegram Bot Notification
- [ ] Telegram bot online with valid token
- [ ] Bot sends notification on valid event trigger
- [ ] Spam/rate limiting checks
- [ ] Downlink test: respond to commands (optional)

## 🛠️ 9. System Resilience & Edge Case Testing
- [ ] Power loss simulation and recovery test
- [ ] Network failure handling (delayed upload retry)
- [ ] Node failure recovery (Kubernetes HA)
- [ ] Full storage test (MinIO) + alert mechanism

## 📈 10. Performance Testing
- [ ] Detection latency benchmarking (with/without Coral)
- [ ] Transfer latency (from capture to UI)
- [ ] Cluster performance under simulated load
