# SnapInventory

Turn a photograph into a checked inventory list you can download. In this three-hour introductory lab for BS Artificial Intelligence at SEECS, NUST, you wire a pretrained object detector into a Python web app, test your code, and deploy it online.

**[Open the lab handout (`LAB.md`) →](LAB.md)**

Everything runs in your browser with GitHub Codespaces and deploys to Streamlit Community Cloud—no local setup, webcam, API key, or paid plan is required. The pretrained model and sample photos are included.

![SnapInventory detecting office equipment such as chairs, monitors, a keyboard, books, and a potted plant in the main sample photo.](docs/completed-example.png)

---

## Project submission

*Students: complete this section after deploying your app (see Section 7 of `LAB.md`). Answer the three questions in your own words (1–2 lines each) without using AI tools.*

- **Live app:** *(paste your `https://snapinventory-m2mrvvhwtzaxorqz7hssxq.streamlit.app` link here)*

### Confidence threshold experiment

1. **Using the `Office equipment` sample photo, choose two confidence settings that produce different inventory results. What settings did you choose, and how did the detected objects and their counts change?**
   *0.30 gives 16 objects 
    0.35 gives 10 objects
    I changed the minimum confidence setting 
    The detected object count changed because the threshold for the minimum acuracy percentage changed*

2. **Which function you implemented controls this behaviour, and how does it decide which detections to keep?**
   *filter_predictions implements this behaviour. It keeps the detection that are above a specific threshold*

3. **In a real warehouse, store, or lab inventory system, what practical problem could happen if this threshold were set too low or too high?**
   *If the threshold is set to low it may give inaccurate readings such as it may add a tray to a cup class etc
    if it is set too high like 99% it may not give any result because it will rarely be 99% that a specific thing is the same as it predicted *
