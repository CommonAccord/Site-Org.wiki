**Release process**: now that I have started codifying internal docs, so that I can try with the process, I am using the following process to share these docs:

- step 1: all internal docs are in a Gitlab instance that is used for internal purposes only

- step 2: once docs are codified, I clean them up with make them anonymous, and I copy them in the Github branch I created. This branch is not shared (excluded from commit process), but I can verify that the docs are indeed clean (QA)

- step 3: once I confirm the docs are clean, I copy them into a Jam directory I created, so that they can be shared back to Github.