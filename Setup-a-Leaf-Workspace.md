Basically this shows how to setup a leaf workspace:

```
developer@ubuntu:~/leafWorkspace$ cd mqttClient-for-Legato/
developer@ubuntu:~/leafWorkspace/mqttClient-for-Legato$ leaf search -t wp76xx -t latest
Fetching remote legato-stable
Fetching remote legato-dev
┌────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                              3 packages - Filter: only master and +wp76xx and +latest                              │
├────────────────────────┬──────────────────────────────────────────────────────────┬────────────────────────────────┤
│       Identifier       │                       Description                        │              Tags              │
╞════════════════════════╪══════════════════════════════════════════════════════════╪════════════════════════════════╡
│ swi-fx30-cat1_2.0.0    │ SDK for FX30-CAT1 (Release R16.0.1.006 + Legato 19.11.5) │ latest,wp76xx,fx30-cat1,stable │
│ swi-wp76_5.0.0         │ SDK for WP76 (Release 16 + Legato 19.11.2)               │ latest,wp76xx,stable           │
│ swi-wp76_5.2.0-onlycap │ SDK for WP76 (Release 16 + Legato 20.08.0)               │ latest,wp76xx,dev              │
└────────────────────────┴──────────────────────────────────────────────────────────┴────────────────────────────────┘
developer@ubuntu:~/leafWorkspace/mqttClient-for-Legato$ leaf setup RVD_WP76 -p swi-wp76_5.0.0


```
Follow the advises on the screen and accept licenses and download etc.

finally start the leaf shell:

```
developer@ubuntu:~/leafWorkspace/mqttClient-for-Legato$ leaf shell
	Leaf Shell /usr/bin/bash, (instead of /bin/bash,) started.

(lsh:RVD_WP76)developer@ubuntu:~/leafWorkspace/mqttClient-for-Legato$ 
```
