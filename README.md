# Computer Vision Identification of Production Tools
Customer: Toyota <br>
Members: James Parker, Rami Abeyrathne, Nathan Rink, Logan Andrews 

## Overview
This application allows the user to take pictures of castings, match them to a pre-existing CAD model, and submit them to the execution system.   

## Usage Guide 
A requirements.txt is provided to quickly install the required dependencies. 
Before beginning the user should create a `cad_files` folder within the top level director and store any key CAD models in there. 

Create the CAD images required for the matching process. <br>
`python part_identifier.py build --cad-dir cad_files`

Start the web server, and go to the local host address `127.0.0.1:5000`. This is a testing environment, the website should ideally be hosted on a server rather than a local host. <br>
`python server.py `

Then following the instructions given on the page the user should be able to successfully match photos of a castings to the castings CAD model. 
> 1. Start a new check-in.
> 2. Take one close-up of the identification number.
> 3. Take four pictures of the casing, one from each corner.
> 4. Review the identification result and confidence.
> 5. Confirm or correct the matched casing and submit.

## Individual Usage Guides 
### part_identifier.py <br>

Pipeline <br>
  1. build:    STEP -> mesh -> Open3D renders (42 viewpoints x 2 lights) -> DINOv2 
               embeddings of every render (x4 in-plane rotations) -> FAISS index.
               Everything is cached by STEP file hash; re-running only processes 
               new or changed CAD files. 
  2. query:    photos (background already removed, part on white) -> DINOv2 global 
               embedding shortlists the closest render views of each part -> DINOv2 
               patch features are matched photo-vs-render (mutual nearest neighbours +
               ratio test) and checked for geometric consistency (RANSAC affine). 
               A part's score = fraction of the photo's part area with verified 
               matches, averaged over all photos. Each photo also votes. 
               Verdict is CONFIDENT when the winner leads the runner-up by 
               >= MIN_MARGIN, otherwise UNCERTAIN (have a person confirm). 

Command line <br>
  `python part_identifier.py build  [--cad-dir DIR]` <br>
  `python part_identifier.py query photo1.png photo2.png photo3.png photo4.png` <br>
         `[--parts 2299_61 2299_71]  # limit to the parts expected in this delivery ` <br>
         `[--json result.json]`

Python <br>
  `from part_identifier import PartIdentifier` <br>
  `result = PartIdentifier().identify(["c1.png", "c2.png", "c3.png", "c4.png"])` <br>
  `result["part"], result["verdict"], result["margin"], result["candidates"]` <br> 

Photo guidance: 4 photos, one from each corner of the casting, from about chest height <br>
looking down (~30-60 deg), whole casting in frame and filling most of it. <br>

Requires: numpy, pillow, trimesh, cadquery, open3d, torch, torchvision, faiss-cpu <br>

### idIdentifier.py
Runs as a command line script. <br>
`python ./idIdentifier.py imagePath` <br>

The script will output a photo showing the text, what the program thinks the text is, and bounding boxes around the key text. <br> 

### objIdentifier.py
Runs as a command line script <br>
`python ./objIdentifier.py imagePath ` <br>

The script will output a new photo. This photo will be of the object with the background removed. 

## Compiling into an executable 
We used [Nuitka](https://Nuitka.net) to compile python code into a C executable. 

## Current Application Objectives
- Establish a method to connect with the in-house execution system and the applictaion.
- The obj extractor (and potentially the id) should explore finding ways to extract induviudal objects from input pictures that contain many object.
- General optimizations for speed.
- The user should be able to put in as many inputs as needed. The user should be able to input more castings while the previous ones are running. 
