# Fruit and vegetable model

`produce.onnx` marks fruits and vegetables in an 8x8 grid on a 256x256 picture, and gives one certainty for each kind.

- Named: apple, banana, orange, mango, grapes, lemon, pineapple, watermelon, pomegranate, papaya, guava, strawberry, pear, peach, kiwi, coconut, lychee, muskmelon, cherry, tomato, potato, onion, garlic, carrot, radish, beetroot, cucumber, cabbage, cauliflower, brinjal, lady finger, chilli, capsicum, pumpkin, peas, beans, corn, leafy vegetable, mushroom, bitter gourd, pointed gourd, spiny gourd and snake gourd.
- Switched off, because there were too few photos to trust them: ginger, bottle gourd, jackfruit, custard apple and sweet potato. Ridge gourd is not known at all.
- Backbone: MobileNetV3-Large (`timm/mobilenetv3_large_100.ra_in1k`, Apache-2.0), fine-tuned.

## Training photos

- Google Open Images V7, about 9,900 photos (images CC BY 2.0, annotations CC BY 4.0).
- BanglaVeg, Ahmed et al., CC BY 4.0.
- SeasVeg, Bappy et al., CC BY 4.0.
- AFruitDB, Mojumdar et al., CC BY 4.0.
- FruitNet: Indian fruits image dataset, Meshram and Patil, CC BY 4.0.
- The last four were taken from the Project AgML copies on Hugging Face. Photos were shrunk, and some fruits and vegetables were cut out and placed on other photos.

## Results

Measured on photos kept out of training. The certainty levels were chosen on the same photos, so expect somewhat worse results in real use.

- Open Images: 821 of 882 checked names were right. 63 percent of the fruits and vegetables were found.
- The four market datasets: 524 of 530 names were right, 96 percent found. These are mostly clear, close photos.
- 2,302 photos of rooms, streets and stairs without a fruit or vegetable label: 39 were given a name. Some of these may really show one.

It cannot tell whether food is fresh, clean or safe to eat.
