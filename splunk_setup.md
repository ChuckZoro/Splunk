# Splunk Home Lab Setup

## Steps
- Install Splunk Enterprise on Mac OS
- Enable receiving in Splunk Enterprise (http://localhost:8000)
- Install the Forwarder on Windows
- Configure Windows Security log collection

## Install Splunk on macOS
- I download Splunk Enterprise from the official website: https://www.splunk.com
- I selected the .dmg file, which is an Apple disk image.


<img width="680" height="328" alt="Screenshot 2026-12-24 135047" src="https://github.com/user-attachments/assets/d5a8828d-38f1-4c4a-9c93-7d199e4a15de" />

## Proof of splunk installation


<img width="1710" height="1107" alt="Screenshot 2026-12-24 at 1 14 55 PM" src="https://github.com/user-attachments/assets/35ccb7ec-b816-4b59-9f27-2e3d93c780f0" />

## Configure enable receiving
- I went to Settings > Forwarding and receiving > Configure receiving, then selected Add new.
- Port 9997 is typical for splunk.
- This step is important because enabling receiving tells splunk what port to listen on for forwarders from other computers to send their logs.


<img width="1081" height="280" alt="Screenshot 2026-12-29 at 3 21 25 PM" src="https://github.com/user-attachments/assets/65f7c67b-e2cb-4799-b524-e94de3f1078c" />
