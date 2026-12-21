---
title: "version0.65"
github: "https://github.com/NeerajR18/version0.65"
description: "A 65% bluetooth keyboard using a nice!nano v2 clone, supermini nRF52840. \nPlease note, the supermini in the CAD model is without headers, after adding the headers, it would be taller than the switch. Rest, the case has been split for 3d printing and I have tried my best to reduce the BOM. The keyboard has gateron blue switches. \nAlso, I have used a local PCB service because the customs charges will exceed the cost of making it locally, the difference was around 8 dollars on jlcpcb."
created_at: "2026-06-14"
total_time: "22h 20m"
---

# Journal 1

I started my first project for KEEB!

I have decided to make a Leopold 660m layout keyboard, a wireless keyboard with the Supermini nrF52840.
Now, I had to find some reference keyboards since I have not used the Supermini or made a wireless keyboard.
I found a great project on a 65% keyboard. It uses through hole components but that is not a big problem, since I know how the matrix and connections work. I only needed to refer to the battery connections and the GPIOs I can use.
This is the reference I found : https://github.com/RafaelCasamaximo/voidPointer
This is a really great project in my opinion and since it was already built, it was even more helpful.
All I had to do now was make the schematic, assign the footprints and start building!

I like minimal keyboards, so I have only the keys, the supermini and a sandwich mount case (or integrated plate) case.
The repo I was referring to also had a slider switch, which was pretty cool!
I added all the components, and placed them according to the reference.
I also had fewer switches compared to the reference, so I made some changes to the matrix.

While I do not have all the images of my schematic building process, I do have the full schematic ready. 
I am using Gateron hotswap sockets for this keyboard, along with SOD-123 diodes. All my footprints are from the marbastlib library(along with supermini)

<img width="975" height="517" alt="image" src="https://fabricate.hackclub-assets.com/47a3936d54a9ed49ceedfea7fb191077a93e7d652825c840e495e265dc908928/image-png/367d3ed0-541b-4b01-a5eb-d9276d812d54.png" />


I assigned footprints and now I have to place all the components.
For this, I used the grid from the guide,and the generated plate from the ai03 plate generator.

#### Time taken - around 2 hrs to make the schematic and place all switches.

# Journal 2

Today, I did the entire PCB layout!
This is my favourite part of the entire PCB design because it really gets me thinking because of constant changes to the layout and I get to crashout.

<img width="975" height="343" alt="image" src="https://fabricate.hackclub-assets.com/0a3aef14e9894c07aaa794095c348ae62e8d0342979deac6704d28b4f9000952/image-png/00c1f792-39a0-41db-a3b2-d841cb9ccb86.png" />

I had already laid down the keys, so all I had to do was routing. I had also not laid out the diodes and added the stabilizers correctly. The Leopold does not have a very long right shift so, I had to change those, and also while updating the schematic, some of the footprints were changed only in the PCB editor, which caused it to change.
I fixed everything, then I decided that the top right of the PCB is the best placed for the supermini. It increases the height a bit, but yes, that is inevitable imo but it is also almost equivalent to the size of the Leopold 660m(with case but yes since this is custom, I have my say ;D )

This is how the keyboard looked after I placed the diodes.

<img width="975" height="444" alt="image" src="https://fabricate.hackclub-assets.com/2fbbd99d5755f1314da484ef3fa426640f7c541c5020f09d0d6135eea2a7b57d/image-png/2186d92b-974c-4675-a3e9-0fce7f35b79e.png" />

Now, routing is always a challenge with the matrix, as it can be optimised in such a way that there is no need for vias and it looks clean.
I had to change the pins many times while routing this.
I routed all the diodes first. I have my own way of routing diodes so that it passes with some gap with the holes.
Sure, the normal way is fine but there is always a risk.

<img width="975" height="321" alt="image" src="https://fabricate.hackclub-assets.com/7acb9821c75f37aac077c3528b1c6d59ddb0218121a0534655d2de14542c1266/image-png/88e2e5bc-a78c-4242-a6a6-0a2eeb918aaa.png" />

Here are some images of the PCB routing process-

<img width="975" height="431" alt="image" src="https://fabricate.hackclub-assets.com/d479556f136e8535af75aeab9f91e3607e77b3f363dfd08bbf32525e29ac31aa/image-png/54597d34-61b2-4f1d-994e-ef3dd42188b0.png" />

This was the first routing layout I did. The GPIOs were unreachable and the traces were too far apart, increasing the width of the PCB.
I changed this.

I changed my pins a few more times and reached to this layout. All that was left were the ground connections and battery connections.
I added the battery connections.
<img width="975" height="406" alt="image" src="https://fabricate.hackclub-assets.com/2fc0a8aa67100f5076ac3b12183012c070bef127363d344b03bee1cfdbea9fcb/image-png/2eb1f3b3-f9ab-45db-86e3-848689b6e513.png" />


I then added a ground plane on both sides to finish the PCB. I also made the edge.cuts to finalise the board edges.
This is how it looks.
<img width="975" height="435" alt="image" src="https://fabricate.hackclub-assets.com/fb2f3ffa5a5983e72b0852232122045dfaad1256034301b0c614f292aa315b6a/image-png/f66f610b-1767-4e10-a06b-95342a35d1e5.png" />

DRC was run, and no errors occured!
I need to add some silkscreen, and add keycaps and switches to the PCB to move to CAD.

#### Time taken - around 2.5 hours to finish up the PCB routing, remaining layout etc. (I also changed many things in the schematic for the PCB, thus the long time.)

# Journal 3

Now, I started by adding the keycaps. Since I have already done a PCB design, I had a easy way to add the switches and keycaps, by taking the x,y,z and angle values and noting them and directly plugging them in. This is also a fun but time taking part
This is how the first keycap looks-

<img width="975" height="698" alt="image" src="https://fabricate.hackclub-assets.com/edaab5fcaf6e9877a5737762a280a877340ecad9e6228107e126ea6e7c03e5ba/image-png/9443f5db-09f8-4591-9163-d6cfffd986e5.png" />


KiCad crashed on me once today while adding the keycaps

Here is me adding the backspace keycap
<img width="975" height="800" alt="image" src="https://fabricate.hackclub-assets.com/af9414cdeffae2ec22fb4c4695b4c9b7ea79d0b8e87ab0555e878a1ad5410c31/image-png/255bf1e8-9751-46da-b8db-32ca4d403cdf.png" />


This is some tiresome work, but here is the PCB after I added half of the keycaps
<img width="975" height="471" alt="image" src="https://fabricate.hackclub-assets.com/63f97e845a06cb2a1a452b4b2f57fd7bc0ce265cd1bb51f14d78546088e145d8/image-png/b4c70947-02a5-4fe2-a91b-dd41867b5525.png" />


And the last keycap 
<img width="952" height="939" alt="image" src="https://fabricate.hackclub-assets.com/80459a850298cb25222733e962d04cc7b2933a7ee03e9b28b2c751f35705b985/image-png/ee1c944f-eb4f-4d82-a18f-3aa09f05ea4a.png" />


This is how the PCB looks 
<img width="975" height="419" alt="image" src="https://fabricate.hackclub-assets.com/b559b01b45a5b8c96a03eecabde117f83d02fc28e16c78017b25a0d9eff61702/image-png/8c3a4e67-9e67-4460-b08c-d25fdb9f5239.png" />


#### Time taken - 50 minutes to manually add and align all switches and keycap models.

# Journal 4

I started CAD today. I have decided for a sandwich mount case. I also will leave out the space for the devboard.

I imported the the .step of the PCB from KiCad to Fusion.

<img width="975" height="600" alt="image" src="https://fabricate.hackclub-assets.com/d173c07ebba6feb81c847409e5981483b33efba75513904f8a312cd37e9b4d8a/image-png/bf0bb9c8-3059-4dab-a2f0-d32916a1e5a4.png" />


Then, I made a sketch to make the base.
The base was made to have 8mm thick walls on each side.

<img width="975" height="498" alt="image" src="https://fabricate.hackclub-assets.com/0a6fa46c3d3200103d9600995d07b3a04a88cd348627c9c7b79b3067dc22012a/image-png/d3b67d1c-10ae-4eed-ad4e-c73a4b1d8252.png" />


I then extruded only the base under the pcb. 

<img width="975" height="596" alt="image" src="https://fabricate.hackclub-assets.com/c48ac0436b30c324c2539beadcce0b458c89b437c967c385ba10b3b9127a8e65/image-png/85a8bdc2-3efe-4172-8219-48666cbd9cda.png" />


Then I made the walls and aligned it to the Top edges of the PCB

<img width="975" height="483" alt="image" src="https://fabricate.hackclub-assets.com/6545833b0a2156232a7df7efa061c4f70b229e4ca2ded4540610becb879e0c4b/image-png/dfd51632-6c08-44f4-9178-72cd80211ac9.png" />

<img width="975" height="542" alt="image" src="https://fabricate.hackclub-assets.com/0596cc229e6914e093806f728ebc142287d0163ac2d2385e51ae97f48a4a9b29/image-png/e17176ab-6eb4-4d7d-8240-e01ff3f208d4.png" />

I then imported the plate.dxf from ai03's plate generator 
<img width="975" height="821" alt="image" src="https://fabricate.hackclub-assets.com/6cdccef434e3a29deed88f60095e14ce8c5f8735a3ff48069e0ef1453952339d/image-png/4d52b7d2-3ea4-4662-b057-0ede3afadd88.png" />

I then aligned the plate to the keycaps, extruded the sides to match the entire base length.

<img width="975" height="442" alt="image" src="https://fabricate.hackclub-assets.com/fc404f6f6587f56f810460d2e1619945f40167b7dd6efda6d4743ea300b8c387/image-png/96166930-9d39-4031-ae59-fef807d3c5ea.png" />

<img width="975" height="783" alt="image" src="https://fabricate.hackclub-assets.com/7acb40b987e6d374e45b93a036910b32d65242df4dd39ce24782d5d69c8d421f/image-png/9a8e42c2-b733-49cc-8d1d-aa097625ab6e.png" />


This was the case halfway done.
<img width="975" height="483" alt="image" src="https://fabricate.hackclub-assets.com/58b505c13303521f041eb1f2419d372bacb72e2bc63237870c8ffbc9253debec/image-png/2a6b7f89-0e05-4cfb-9293-6d3a5b008286.png" />


I then made the top part of the sandwich from the same sketch I used for the walls.

<img width="975" height="698" alt="image" src="https://fabricate.hackclub-assets.com/33d15946f496321a91f7117122fe0588870df38014385a7df24b342dade1687f/image-png/6c015ed4-8199-4556-9775-9a89fd109660.png" />


Finally, I ended up with this

<img width="975" height="600" alt="image" src="https://fabricate.hackclub-assets.com/de6ab2b03c8c9df3800bc2f4f114c37db37be756a0e4ac578d95e2e0861bb7f7/image-png/57720318-4b72-4a2e-8ead-82faa1245e08.png" />


I made the holes for countersunk hex screws.
<img width="975" height="760" alt="image" src="https://fabricate.hackclub-assets.com/66b1f49cf277f721bbffa2350a467edaa9c4fe25f839bbf6e9e228d71f50914a/image-png/bbba5f2b-ec6a-422d-8b11-76dc15d81ca0.png" />

<img width="975" height="532" alt="image" src="https://fabricate.hackclub-assets.com/5b99c779e55af0fbcb768195d8bdfb97426f856e02f395b9e9d77c7620aebe71/image-png/4dbc8c0e-9097-487d-bdda-12ef8e441faa.png" />


I added the screws in Fusion.
<img width="975" height="467" alt="image" src="https://fabricate.hackclub-assets.com/5d6e30b618476f52aa7705279f179849293b0aa716fde67edd0beec98831207b/image-png/e6d47ee0-80ca-48c5-b858-f48383fdc45e.png" />
<img width="975" height="465" alt="image" src="https://fabricate.hackclub-assets.com/0fd829abf6800d2f6811559c42ffa00b8160e6cf4a1749c1c6f9e7ee0313d324/image-png/7dc3d2e8-cfc9-4a76-8629-35714e3c21ce.png" />


#### Time taken- around 2 hours for entire case design.

# Journal 5
While the earlier case will work, hobbyist 3d printing cannot accomodate such large sizes. So, to counter this, I designed another case of the same layout, split in 3 pieces in the base and a top with 2 pieces, making an integrated plate case.

I started with a new sketch with same measurements.
<img width="975" height="490" alt="image" src="https://fabricate.hackclub-assets.com/41ea892d16215276d00a8ee144d472ef9a39bd52285b564735d94ea8b3dab79c/image-png/deb54e4a-0c79-4298-bc58-99f1d73d53de.png" />


I extruded all the base parts one by one
<img width="975" height="538" alt="image" src="https://fabricate.hackclub-assets.com/f2966b7d8ab4c67e5c543276884e156a3dd75c7e2f4ae7400a03e092383cf6b5/image-png/08bcca8b-a8bf-49e0-b874-ace5a159271e.png" />


Next, the walls 
<img width="975" height="546" alt="image" src="https://fabricate.hackclub-assets.com/0d3d13703a55f14d267c84428838ef2956dceffdd81f91fd3ecf52abe96f69e3/image-png/25e1a420-f5b7-429f-8626-5062ebc2600c.png" />


Aligned everything.
<img width="975" height="363" alt="image" src="https://fabricate.hackclub-assets.com/7e70f67672f55ad68aa39c1e2904516a64e8ffb1e32f40480f7466337b5c195c/image-png/7df0c344-92e5-433c-9719-4af4c7d05011.png" />


I imported the plate and then extruded it and aligned it with the switches.
<img width="975" height="281" alt="image" src="https://fabricate.hackclub-assets.com/43acea3f391d2d2c2d1f4bf97cf2ba2224cea1371d0d721e2df9851da82ba6b6/image-png/36d3ad14-d988-4956-a064-41a236d6215c.png" />


Then extruded the sides to complete the plate.
<img width="975" height="602" alt="image" src="https://fabricate.hackclub-assets.com/07694ca9edbc15a34ccf24bd9a97c42405cf2ffd78ef47d0aada5bf2faf0f4ba/image-png/f7e44541-6618-4fd5-90f8-9025da09234b.png" />


After fixing the walls, this is how the case looked.
<img width="975" height="494" alt="image" src="https://fabricate.hackclub-assets.com/bdaba7a3b2b585b1a82fa2837d75fe64d1588cc8618c10039c15f63cbf8e9ffe/image-png/92329579-87b5-41a7-81bb-21e1105658ed.png" />
<img width="975" height="635" alt="image" src="https://fabricate.hackclub-assets.com/c2141238b4f2e958e461c24c202b0d5966752027635a03db424285cb42b13595/image-png/40b84179-b582-46a5-ad02-21c19554448a.png" />


I then added the extruded the top part
<img width="975" height="433" alt="image" src="https://fabricate.hackclub-assets.com/16835f42d5e99deaa7c10741fd9e745f20715f89308cc1bea404c32114df4159/image-png/ffabd2e8-249d-4e7e-a42e-d589d61ed183.png" />

I cleaned up everything, made the cutout for the nice!nano.
I added colors to the keyboard and the color scheme I am going for.
<img width="975" height="554" alt="image" src="https://fabricate.hackclub-assets.com/cb178a5018364631faf13f08cb954eb752b62c367a516830f0c86a5549bb4e15/image-png/b784a5a9-0ef8-4f3b-8524-c8ae053b6932.png" />


Then I added holes for the screws
<img width="975" height="417" alt="image" src="https://fabricate.hackclub-assets.com/a7aa9a54ce8788605b2ba09f3e215f0d77a362fa1bfb6c7ab9822493313ad16d/image-png/67f9bf0a-bba2-40fc-8f22-ac912fea14ca.png" />


Inserted screws
<img width="975" height="423" alt="image" src="https://fabricate.hackclub-assets.com/196dccbebb82c739c36975adebc4b0932efa40891b1aea4b821a4aa83897734b/image-png/a6df24b6-c662-45b1-b29d-1d0e4a129711.png" />
<img width="975" height="504" alt="image" src="https://fabricate.hackclub-assets.com/9af3b16cf21642f15a01990371998987315309b88dace824d5cf4d46a8fc159d/image-png/c2d3e96b-90d8-4392-acc8-e0c80b6fa02a.png" />


For the split case, I also added small tab like structures to help for structural integrity
<img width="322" height="314" alt="image" src="https://fabricate.hackclub-assets.com/60d14f6f26c8b4bc3248e38e6d54256a42eca098b1dcec0d5c8f54125108a44a/image-png/116922b7-fc8c-4ff9-8756-d8beee176235.png" />


And done!

#### Time taken - around 1.5 hours for split case design. 

# Journal 6
I made the firmware for the keyboard. I am using ZMK, which is pretty new to me and so are bluetooth keyboards.
This was a pretty huge task. I first set up ZMK on my device using the docs.
<img width="975" height="527" alt="image" src="https://fabricate.hackclub-assets.com/9ecfd317d6daad39afdafb3e88bff6dbe7f1e56ab60d6952a7a4a9f64e62d132/image-png/f13aae17-eeb3-4bdc-a348-05d4822ad848.png" />

After this, I edited the keymaps and all config files, and made the .uf2 file.
The firmware itself was pretty easy to do but the configuration and manual assignment was pretty slow from my side, and I had to keep verifying it.
It took me 9 commits to fix the errors to build the .uf2 file.
Anyways, I am ready to submit. I have also made the BOM and repo.

#### Time taken- around 1.5 hours for firmware.

# Journal 7

I made some changes to the PCB. I removed the two extra keys, which opened up some space for the microcontroller board. 
This kept the width same but height reduced to 100mm.
I changed the scehmatic accordingly.
<img width="975" height="567" alt="image" src="https://fabricate.hackclub-assets.com/c40f943771bf2ddf0114d00521d8be919986774c685a0e016a83d1599b43d9d3/image-png/8925c9e9-edcb-473f-a872-264108e577b7.png" />
I decided to reroute the PCB from scratch.
<img width="975" height="406" alt="image" src="https://fabricate.hackclub-assets.com/463b614e9789afeb76207a3c117600f8c80188fa7d36a6f0129b071a3f16d408/image-png/651b39b4-dba0-479f-85b5-828dbb431ca3.png" />
I first started with the rows
<img width="975" height="310" alt="image" src="https://fabricate.hackclub-assets.com/5ef622ff43a969560acb0e156880daec47b20eb81c85c0cc337b5bba2bbfcb30/image-png/ef2cff2f-1037-4aff-939c-600a79a7546f.png" />
Then connected the diodes
<img width="975" height="346" alt="image" src="https://fabricate.hackclub-assets.com/b9d28af3be6ef9b6457d4ad83a38648e3dc1381bb3b9a95cd01537d325f8a09d/image-png/01c1bdce-3ee4-44ff-938e-a1026725acb2.png" />
After that, all the column pins were connected.
<img width="975" height="340" alt="image" src="https://fabricate.hackclub-assets.com/3b141eda9951aeaf775f04b05ece14007708ecbe7e5ddf5a5e48fefea3b7854f/image-png/1b1e1792-c9c2-4833-a58c-2a92df1ee34c.png" />
I then connected everything to the devboard.
<img width="975" height="340" alt="image" src="https://fabricate.hackclub-assets.com/414cb88503ff09610409e863ede40b95621938369cd230ea949dc53a53f5e2ba/image-png/283f3763-15f7-45dc-bcf7-9012e4a7f9c2.png" />
Now this took me some time because the spacing and clearances had to be looked after, and the traces had to travel a lot.
The column pins went through many regions, including below the spacebar between row routing etc.
It was fun to do.
I finally added a GND plane
<img width="975" height="371" alt="image" src="https://fabricate.hackclub-assets.com/a26be12c6138d6c6b11be50be913a74cc1bfb4e02f867f3f3526ee120245d4e2/image-png/ea543b9c-b6d9-4146-872b-70df4c8aa936.png" />
DRC also did not give any errors.

#### Time taken- around 1.5 hours for redoing the PCB from the start.

# Journal 8

Since, I changed my PCB, my case will also have to be changed. So, I did that.
I first imported my PCB step file from KiCad to Fusion
<img width="975" height="431" alt="image" src="https://fabricate.hackclub-assets.com/bf7d8449252c01bac2b4f2f95a1a6f0f3d96a1663bdc8732508e95dfeeb048cf/image-png/11e686c4-da37-486a-8321-0340a5e653f6.png" />
After that, I made a sketch for the base (split).
<img width="975" height="517" alt="image" src="https://fabricate.hackclub-assets.com/14e94ebc078bbffd0513a39ac379d53aef4f817aa50214705a3a896e972c6621/image-png/0a220fe7-12a6-41e2-ba3a-222a9f8ff31f.png" />
I extruded 3mm to make the base.
<img width="975" height="373" alt="image" src="https://fabricate.hackclub-assets.com/a0666b38ff08e417c8f75e65ad162d1457fcbcef631d25b721dd270a679895be/image-png/048613cd-b70d-4456-b087-238b5c819796.png" />
I then extruded the walls.
<img width="975" height="717" alt="image" src="https://fabricate.hackclub-assets.com/7315f4fef60202d5fc2829ef4e85becb185cd49eb141a6b5ec87d319d33818cb/image-png/e5576a07-0272-4bbe-b368-09c000bb84fb.png" />
After this, I imported the plate.dxf and then split that into two parts.
<img width="975" height="402" alt="image" src="https://fabricate.hackclub-assets.com/2cc5bda9763e3b04a6db47c5e3b223cced444d306086ea8dd7c26a1f4983d133/image-png/5ea5976e-acb2-4d28-ac59-0b841bc67edc.png" />
I extruded one part and aligned it with the switches
<img width="975" height="590" alt="image" src="https://fabricate.hackclub-assets.com/cfcd2c59c973a97c3b87e79cd45a75fbe8ef7f00f775b87de1eae90bb8bbb47b/image-png/47e49dae-ea98-4762-8d6f-1a71e88704cb.png" />
I did the same with the other part
<img width="975" height="494" alt="image" src="https://fabricate.hackclub-assets.com/17956836a96fe2bf2bebe02dba7f876a10d514245aba17ab4f786909b4a3f23a/image-png/5c852c6c-0626-4bb8-a82e-5eb35125cb63.png" />
I then extruded all the edges to match the base.
<img width="975" height="442" alt="image" src="https://fabricate.hackclub-assets.com/a00ba3425a6b14b849a8aa92d07067115f25361367b0c73d0cbdd24195eddb9f/image-png/326e0871-c752-4bb8-b0e5-c239092a6a8d.png" />
I then made the sketch for the extrusion for the top part.
<img width="842" height="548" alt="image" src="https://fabricate.hackclub-assets.com/62c89b1b22cb7ae8596cbceee8cdb56dd3d306a10a21cb2608e4b9113262ae23/image-png/3e12121a-1a3b-44b3-b72d-92052397434b.png" />
Combined it
<img width="975" height="366" alt="image" src="https://fabricate.hackclub-assets.com/860d414ffb55c4c2191eb8c726ab4eae1be61970d5f69390372a2638909a3135/image-png/7599d8a9-d387-460b-adb8-0b3ac6ccb286.png" />
I did the same steps for the other parts and added some fillets.
<img width="841" height="561" alt="image" src="https://fabricate.hackclub-assets.com/8e73c7ea23cf3f225dcbc6d795cb1d1cd735ea150fb613285e06c40af7b98599/image-png/00ab00f7-a329-418c-9a54-2196af498327.png" />
After that, I made the sketch for the MCU board.
<img width="878" height="442" alt="image" src="https://fabricate.hackclub-assets.com/99f3d6a340d49860d166fbfdaf934f0a0e50592b985cff307a3425f60527e3b2/image-png/a4ddd8e6-b741-4a4a-b79b-52e52aa2ad8c.png" />
Then I cut the portion
<img width="975" height="423" alt="image" src="https://fabricate.hackclub-assets.com/aed222caf77ad7810fa7f9b7ce1f8bcab617e639965b3e7edbce9f583539a545/image-png/cbfa7adf-fd74-4dff-a822-e72ee967ba9f.png" />
Added the color scheme
<img width="975" height="667" alt="image" src="https://fabricate.hackclub-assets.com/dae469acbf1deb98e58f6c9d810d5ff1b83d8a26084b337c936afba3e3f2f1cc/image-png/d511c28f-e18b-427b-989b-19a3d713c4a2.png" />
Made Holes for the screws,
<img width="975" height="427" alt="image" src="https://fabricate.hackclub-assets.com/619c7a49c0d45931195d856a1371213d624c6b7bb06a89e3f32a43f618d865e7/image-png/45af7d37-d9d3-4090-9d9d-9c344cadcaf0.png" />
Added screws.
<img width="975" height="354" alt="image" src="https://fabricate.hackclub-assets.com/882769d1d44db6986e0b5fffe98402aa87f1cf622bc4c0eb4dbe772d1eb9006b/image-png/ec5fbd69-399d-493e-866f-316f56187313.png" />
and done!

#### Time taken- around 2 hours for redoing the case.

# June 6, 2026: Journal 1
<!-- fabricate:entry 1598 -->

I started my first project for KEEB!

I have decided to make a Leopold 660m layout keyboard, a wireless keyboard with the Supermini nrF52840.
Now, I had to find some reference keyboards since I have not used the Supermini or made a wireless keyboard.
I found a great project on a 65% keyboard. It uses through hole components but that is not a big problem, since I know how the matrix and connections work. I only needed to refer to the battery connections and the GPIOs I can use.
This is the reference I found : https://github.com/RafaelCasamaximo/voidPointer
This is a really great project in my opinion and since it was already built, it was even more helpful.
All I had to do now was make the schematic, assign the footprints and start building!

I like minimal keyboards, so I have only the keys, the supermini and a sandwich mount case (or integrated plate) case.
The repo I was referring to also had a slider switch, which was pretty cool!
I added all the components, and placed them according to the reference.
I also had fewer switches compared to the reference, so I made some changes to the matrix.

While I do not have all the images of my schematic building process, I do have the full schematic ready. 
I am using Gateron hotswap sockets for this keyboard, along with SOD-123 diodes. All my footprints are from the marbastlib library(along with supermini)

![image](https://fabricate.hackclub-assets.com/47a3936d54a9ed49ceedfea7fb191077a93e7d652825c840e495e265dc908928/image-png/367d3ed0-541b-4b01-a5eb-d9276d812d54.png)


I assigned footprints and now I have to place all the components.
For this, I used the grid from the guide,and the generated plate from the ai03 plate generator.

#### Time taken - around 2 hrs to make the schematic and place all switches.

**Total time spent: 2h**

# June 6, 2026 (entry 2): Journal 2
<!-- fabricate:entry 1599 -->

Today, I did the entire PCB layout!
This is my favourite part of the entire PCB design because it really gets me thinking because of constant changes to the layout and I get to crashout.

![image](https://fabricate.hackclub-assets.com/0a3aef14e9894c07aaa794095c348ae62e8d0342979deac6704d28b4f9000952/image-png/00c1f792-39a0-41db-a3b2-d841cb9ccb86.png)

I had already laid down the keys, so all I had to do was routing. I had also not laid out the diodes and added the stabilizers correctly. The Leopold does not have a very long right shift so, I had to change those, and also while updating the schematic, some of the footprints were changed only in the PCB editor, which caused it to change.
I fixed everything, then I decided that the top right of the PCB is the best placed for the supermini. It increases the height a bit, but yes, that is inevitable imo but it is also almost equivalent to the size of the Leopold 660m(with case but yes since this is custom, I have my say ;D )

This is how the keyboard looked after I placed the diodes.

![image](https://fabricate.hackclub-assets.com/2fbbd99d5755f1314da484ef3fa426640f7c541c5020f09d0d6135eea2a7b57d/image-png/2186d92b-974c-4675-a3e9-0fce7f35b79e.png)

Now, routing is always a challenge with the matrix, as it can be optimised in such a way that there is no need for vias and it looks clean.
I had to change the pins many times while routing this.
I routed all the diodes first. I have my own way of routing diodes so that it passes with some gap with the holes.
Sure, the normal way is fine but there is always a risk.

![image](https://fabricate.hackclub-assets.com/7acb9821c75f37aac077c3528b1c6d59ddb0218121a0534655d2de14542c1266/image-png/88e2e5bc-a78c-4242-a6a6-0a2eeb918aaa.png)

Here are some images of the PCB routing process-

![image](https://fabricate.hackclub-assets.com/d479556f136e8535af75aeab9f91e3607e77b3f363dfd08bbf32525e29ac31aa/image-png/54597d34-61b2-4f1d-994e-ef3dd42188b0.png)

This was the first routing layout I did. The GPIOs were unreachable and the traces were too far apart, increasing the width of the PCB.
I changed this.

I changed my pins a few more times and reached to this layout. All that was left were the ground connections and battery connections.
I added the battery connections.
![image](https://fabricate.hackclub-assets.com/2fc0a8aa67100f5076ac3b12183012c070bef127363d344b03bee1cfdbea9fcb/image-png/2eb1f3b3-f9ab-45db-86e3-848689b6e513.png)


I then added a ground plane on both sides to finish the PCB. I also made the edge.cuts to finalise the board edges.
This is how it looks.
![image](https://fabricate.hackclub-assets.com/fb2f3ffa5a5983e72b0852232122045dfaad1256034301b0c614f292aa315b6a/image-png/f66f610b-1767-4e10-a06b-95342a35d1e5.png)

DRC was run, and no errors occured!
I need to add some silkscreen, and add keycaps and switches to the PCB to move to CAD.

#### Time taken - around 2.5 hours to finish up the PCB routing, remaining layout etc. (I also changed many things in the schematic for the PCB, thus the long time.)

**Total time spent: 2h 30m**

# June 6, 2026 (entry 3): Journal 3
<!-- fabricate:entry 1600 -->

Now, I started by adding the keycaps. Since I have already done a PCB design, I had a easy way to add the switches and keycaps, by taking the x,y,z and angle values and noting them and directly plugging them in. This is also a fun but time taking part
This is how the first keycap looks-

![image](https://fabricate.hackclub-assets.com/edaab5fcaf6e9877a5737762a280a877340ecad9e6228107e126ea6e7c03e5ba/image-png/9443f5db-09f8-4591-9163-d6cfffd986e5.png)


KiCad crashed on me once today while adding the keycaps

Here is me adding the backspace keycap
![image](https://fabricate.hackclub-assets.com/af9414cdeffae2ec22fb4c4695b4c9b7ea79d0b8e87ab0555e878a1ad5410c31/image-png/255bf1e8-9751-46da-b8db-32ca4d403cdf.png)


This is some tiresome work, but here is the PCB after I added half of the keycaps
![image](https://fabricate.hackclub-assets.com/63f97e845a06cb2a1a452b4b2f57fd7bc0ce265cd1bb51f14d78546088e145d8/image-png/b4c70947-02a5-4fe2-a91b-dd41867b5525.png)


And the last keycap 
![image](https://fabricate.hackclub-assets.com/80459a850298cb25222733e962d04cc7b2933a7ee03e9b28b2c751f35705b985/image-png/ee1c944f-eb4f-4d82-a18f-3aa09f05ea4a.png)


This is how the PCB looks 
![image](https://fabricate.hackclub-assets.com/b559b01b45a5b8c96a03eecabde117f83d02fc28e16c78017b25a0d9eff61702/image-png/8c3a4e67-9e67-4460-b08c-d25fdb9f5239.png)


#### Time taken - 50 minutes to manually add and align all switches and keycap models.

**Total time spent: 50m**

# June 14, 2026: Journal 4
<!-- fabricate:entry 1601 -->

I started CAD today. I have decided for a sandwich mount case. I also will leave out the space for the devboard.

I imported the the .step of the PCB from KiCad to Fusion.

![image](https://fabricate.hackclub-assets.com/d173c07ebba6feb81c847409e5981483b33efba75513904f8a312cd37e9b4d8a/image-png/bf0bb9c8-3059-4dab-a2f0-d32916a1e5a4.png)


Then, I made a sketch to make the base.
The base was made to have 8mm thick walls on each side.

![image](https://fabricate.hackclub-assets.com/0a6fa46c3d3200103d9600995d07b3a04a88cd348627c9c7b79b3067dc22012a/image-png/d3b67d1c-10ae-4eed-ad4e-c73a4b1d8252.png)


I then extruded only the base under the pcb. 

![image](https://fabricate.hackclub-assets.com/c48ac0436b30c324c2539beadcce0b458c89b437c967c385ba10b3b9127a8e65/image-png/85a8bdc2-3efe-4172-8219-48666cbd9cda.png)


Then I made the walls and aligned it to the Top edges of the PCB

![image](https://fabricate.hackclub-assets.com/6545833b0a2156232a7df7efa061c4f70b229e4ca2ded4540610becb879e0c4b/image-png/dfd51632-6c08-44f4-9178-72cd80211ac9.png)

![image](https://fabricate.hackclub-assets.com/0596cc229e6914e093806f728ebc142287d0163ac2d2385e51ae97f48a4a9b29/image-png/e17176ab-6eb4-4d7d-8240-e01ff3f208d4.png)

I then imported the plate.dxf from ai03's plate generator 
![image](https://fabricate.hackclub-assets.com/6cdccef434e3a29deed88f60095e14ce8c5f8735a3ff48069e0ef1453952339d/image-png/4d52b7d2-3ea4-4662-b057-0ede3afadd88.png)

I then aligned the plate to the keycaps, extruded the sides to match the entire base length.

![image](https://fabricate.hackclub-assets.com/fc404f6f6587f56f810460d2e1619945f40167b7dd6efda6d4743ea300b8c387/image-png/96166930-9d39-4031-ae59-fef807d3c5ea.png)

![image](https://fabricate.hackclub-assets.com/7acb40b987e6d374e45b93a036910b32d65242df4dd39ce24782d5d69c8d421f/image-png/9a8e42c2-b733-49cc-8d1d-aa097625ab6e.png)


This was the case halfway done.
![image](https://fabricate.hackclub-assets.com/58b505c13303521f041eb1f2419d372bacb72e2bc63237870c8ffbc9253debec/image-png/2a6b7f89-0e05-4cfb-9293-6d3a5b008286.png)


I then made the top part of the sandwich from the same sketch I used for the walls.

![image](https://fabricate.hackclub-assets.com/33d15946f496321a91f7117122fe0588870df38014385a7df24b342dade1687f/image-png/6c015ed4-8199-4556-9775-9a89fd109660.png)


Finally, I ended up with this

![image](https://fabricate.hackclub-assets.com/de6ab2b03c8c9df3800bc2f4f114c37db37be756a0e4ac578d95e2e0861bb7f7/image-png/57720318-4b72-4a2e-8ead-82faa1245e08.png)


I made the holes for countersunk hex screws.
![image](https://fabricate.hackclub-assets.com/66b1f49cf277f721bbffa2350a467edaa9c4fe25f839bbf6e9e228d71f50914a/image-png/bbba5f2b-ec6a-422d-8b11-76dc15d81ca0.png)

![image](https://fabricate.hackclub-assets.com/5b99c779e55af0fbcb768195d8bdfb97426f856e02f395b9e9d77c7620aebe71/image-png/4dbc8c0e-9097-487d-bdda-12ef8e441faa.png)


I added the screws in Fusion.
![image](https://fabricate.hackclub-assets.com/5d6e30b618476f52aa7705279f179849293b0aa716fde67edd0beec98831207b/image-png/e6d47ee0-80ca-48c5-b858-f48383fdc45e.png)
![image](https://fabricate.hackclub-assets.com/0fd829abf6800d2f6811559c42ffa00b8160e6cf4a1749c1c6f9e7ee0313d324/image-png/7dc3d2e8-cfc9-4a76-8629-35714e3c21ce.png)


#### Time taken- around 2 hours for entire case design.

**Total time spent: 2h**

# June 14, 2026 (entry 2): Journal 5
<!-- fabricate:entry 1602 -->

While the earlier case will work, hobbyist 3d printing cannot accomodate such large sizes. So, to counter this, I designed another case of the same layout, split in 3 pieces in the base and a top with 2 pieces, making an integrated plate case.

I started with a new sketch with same measurements.
![image](https://fabricate.hackclub-assets.com/41ea892d16215276d00a8ee144d472ef9a39bd52285b564735d94ea8b3dab79c/image-png/deb54e4a-0c79-4298-bc58-99f1d73d53de.png)


I extruded all the base parts one by one
![image](https://fabricate.hackclub-assets.com/f2966b7d8ab4c67e5c543276884e156a3dd75c7e2f4ae7400a03e092383cf6b5/image-png/08bcca8b-a8bf-49e0-b874-ace5a159271e.png)


Next, the walls 
![image](https://fabricate.hackclub-assets.com/0d3d13703a55f14d267c84428838ef2956dceffdd81f91fd3ecf52abe96f69e3/image-png/25e1a420-f5b7-429f-8626-5062ebc2600c.png)


Aligned everything.
![image](https://fabricate.hackclub-assets.com/7e70f67672f55ad68aa39c1e2904516a64e8ffb1e32f40480f7466337b5c195c/image-png/7df0c344-92e5-433c-9719-4af4c7d05011.png)


I imported the plate and then extruded it and aligned it with the switches.
![image](https://fabricate.hackclub-assets.com/43acea3f391d2d2c2d1f4bf97cf2ba2224cea1371d0d721e2df9851da82ba6b6/image-png/36d3ad14-d988-4956-a064-41a236d6215c.png)


Then extruded the sides to complete the plate.
![image](https://fabricate.hackclub-assets.com/07694ca9edbc15a34ccf24bd9a97c42405cf2ffd78ef47d0aada5bf2faf0f4ba/image-png/f7e44541-6618-4fd5-90f8-9025da09234b.png)


After fixing the walls, this is how the case looked.
![image](https://fabricate.hackclub-assets.com/bdaba7a3b2b585b1a82fa2837d75fe64d1588cc8618c10039c15f63cbf8e9ffe/image-png/92329579-87b5-41a7-81bb-21e1105658ed.png)
![image](https://fabricate.hackclub-assets.com/c2141238b4f2e958e461c24c202b0d5966752027635a03db424285cb42b13595/image-png/40b84179-b582-46a5-ad02-21c19554448a.png)


I then added the extruded the top part
![image](https://fabricate.hackclub-assets.com/16835f42d5e99deaa7c10741fd9e745f20715f89308cc1bea404c32114df4159/image-png/ffabd2e8-249d-4e7e-a42e-d589d61ed183.png)

I cleaned up everything, made the cutout for the nice!nano.
I added colors to the keyboard and the color scheme I am going for.
![image](https://fabricate.hackclub-assets.com/cb178a5018364631faf13f08cb954eb752b62c367a516830f0c86a5549bb4e15/image-png/b784a5a9-0ef8-4f3b-8524-c8ae053b6932.png)


Then I added holes for the screws
![image](https://fabricate.hackclub-assets.com/a7aa9a54ce8788605b2ba09f3e215f0d77a362fa1bfb6c7ab9822493313ad16d/image-png/67f9bf0a-bba2-40fc-8f22-ac912fea14ca.png)


Inserted screws
![image](https://fabricate.hackclub-assets.com/196dccbebb82c739c36975adebc4b0932efa40891b1aea4b821a4aa83897734b/image-png/a6df24b6-c662-45b1-b29d-1d0e4a129711.png)
![image](https://fabricate.hackclub-assets.com/9af3b16cf21642f15a01990371998987315309b88dace824d5cf4d46a8fc159d/image-png/c2d3e96b-90d8-4392-acc8-e0c80b6fa02a.png)


For the split case, I also added small tab like structures to help for structural integrity
![image](https://fabricate.hackclub-assets.com/60d14f6f26c8b4bc3248e38e6d54256a42eca098b1dcec0d5c8f54125108a44a/image-png/116922b7-fc8c-4ff9-8756-d8beee176235.png)


And done!

#### Time taken - around 1.5 hours for split case design.

**Total time spent: 1h 30m**

# June 14, 2026 (entry 3): Journal 6
<!-- fabricate:entry 1603 -->

I made the firmware for the keyboard. I am using ZMK, which is pretty new to me and so are bluetooth keyboards.
This was a pretty huge task. I first set up ZMK on my device using the docs.
![image](https://fabricate.hackclub-assets.com/9ecfd317d6daad39afdafb3e88bff6dbe7f1e56ab60d6952a7a4a9f64e62d132/image-png/f13aae17-eeb3-4bdc-a348-05d4822ad848.png)

After this, I edited the keymaps and all config files, and made the .uf2 file.
The firmware itself was pretty easy to do but the configuration and manual assignment was pretty slow from my side, and I had to keep verifying it.
It took me 9 commits to fix the errors to build the .uf2 file.
Anyways, I am ready to submit. I have also made the BOM and repo.

#### Time taken- around 1.5 hours for firmware.

**Total time spent: 1h 30m**

# June 29, 2026: Journal 7
<!-- fabricate:entry 1604 -->

I made some changes to the PCB. I removed the two extra keys, which opened up some space for the microcontroller board. 
This kept the width same but height reduced to 100mm.
I changed the scehmatic accordingly.
![image](https://fabricate.hackclub-assets.com/c40f943771bf2ddf0114d00521d8be919986774c685a0e016a83d1599b43d9d3/image-png/8925c9e9-edcb-473f-a872-264108e577b7.png)
I decided to reroute the PCB from scratch.
![image](https://fabricate.hackclub-assets.com/463b614e9789afeb76207a3c117600f8c80188fa7d36a6f0129b071a3f16d408/image-png/651b39b4-dba0-479f-85b5-828dbb431ca3.png)
I first started with the rows
![image](https://fabricate.hackclub-assets.com/5ef622ff43a969560acb0e156880daec47b20eb81c85c0cc337b5bba2bbfcb30/image-png/ef2cff2f-1037-4aff-939c-600a79a7546f.png)
Then connected the diodes
![image](https://fabricate.hackclub-assets.com/b9d28af3be6ef9b6457d4ad83a38648e3dc1381bb3b9a95cd01537d325f8a09d/image-png/01c1bdce-3ee4-44ff-938e-a1026725acb2.png)
After that, all the column pins were connected.
![image](https://fabricate.hackclub-assets.com/3b141eda9951aeaf775f04b05ece14007708ecbe7e5ddf5a5e48fefea3b7854f/image-png/1b1e1792-c9c2-4833-a58c-2a92df1ee34c.png)
I then connected everything to the devboard.
![image](https://fabricate.hackclub-assets.com/414cb88503ff09610409e863ede40b95621938369cd230ea949dc53a53f5e2ba/image-png/283f3763-15f7-45dc-bcf7-9012e4a7f9c2.png)
Now this took me some time because the spacing and clearances had to be looked after, and the traces had to travel a lot.
The column pins went through many regions, including below the spacebar between row routing etc.
It was fun to do.
I finally added a GND plane
![image](https://fabricate.hackclub-assets.com/a26be12c6138d6c6b11be50be913a74cc1bfb4e02f867f3f3526ee120245d4e2/image-png/ea543b9c-b6d9-4146-872b-70df4c8aa936.png)
DRC also did not give any errors.

#### Time taken- around 1.5 hours for redoing the PCB from the start.

**Total time spent: 1h 30m**

# June 29, 2026 (entry 2): Journal 8
<!-- fabricate:entry 1605 -->

Since, I changed my PCB, my case will also have to be changed. So, I did that.
I first imported my PCB step file from KiCad to Fusion
![image](https://fabricate.hackclub-assets.com/bf7d8449252c01bac2b4f2f95a1a6f0f3d96a1663bdc8732508e95dfeeb048cf/image-png/11e686c4-da37-486a-8321-0340a5e653f6.png)
After that, I made a sketch for the base (split).
![image](https://fabricate.hackclub-assets.com/14e94ebc078bbffd0513a39ac379d53aef4f817aa50214705a3a896e972c6621/image-png/0a220fe7-12a6-41e2-ba3a-222a9f8ff31f.png)
I extruded 3mm to make the base.
![image](https://fabricate.hackclub-assets.com/a0666b38ff08e417c8f75e65ad162d1457fcbcef631d25b721dd270a679895be/image-png/048613cd-b70d-4456-b087-238b5c819796.png)
I then extruded the walls.
![image](https://fabricate.hackclub-assets.com/7315f4fef60202d5fc2829ef4e85becb185cd49eb141a6b5ec87d319d33818cb/image-png/e5576a07-0272-4bbe-b368-09c000bb84fb.png)
After this, I imported the plate.dxf and then split that into two parts.
![image](https://fabricate.hackclub-assets.com/2cc5bda9763e3b04a6db47c5e3b223cced444d306086ea8dd7c26a1f4983d133/image-png/5ea5976e-acb2-4d28-ac59-0b841bc67edc.png)
I extruded one part and aligned it with the switches
![image](https://fabricate.hackclub-assets.com/cfcd2c59c973a97c3b87e79cd45a75fbe8ef7f00f775b87de1eae90bb8bbb47b/image-png/47e49dae-ea98-4762-8d6f-1a71e88704cb.png)
I did the same with the other part
![image](https://fabricate.hackclub-assets.com/17956836a96fe2bf2bebe02dba7f876a10d514245aba17ab4f786909b4a3f23a/image-png/5c852c6c-0626-4bb8-a82e-5eb35125cb63.png)
I then extruded all the edges to match the base.
![image](https://fabricate.hackclub-assets.com/a00ba3425a6b14b849a8aa92d07067115f25361367b0c73d0cbdd24195eddb9f/image-png/326e0871-c752-4bb8-b0e5-c239092a6a8d.png)
I then made the sketch for the extrusion for the top part.
![image](https://fabricate.hackclub-assets.com/62c89b1b22cb7ae8596cbceee8cdb56dd3d306a10a21cb2608e4b9113262ae23/image-png/3e12121a-1a3b-44b3-b72d-92052397434b.png)
Combined it
![image](https://fabricate.hackclub-assets.com/860d414ffb55c4c2191eb8c726ab4eae1be61970d5f69390372a2638909a3135/image-png/7599d8a9-d387-460b-adb8-0b3ac6ccb286.png)
I did the same steps for the other parts and added some fillets.
![image](https://fabricate.hackclub-assets.com/8e73c7ea23cf3f225dcbc6d795cb1d1cd735ea150fb613285e06c40af7b98599/image-png/00ab00f7-a329-418c-9a54-2196af498327.png)
After that, I made the sketch for the MCU board.
![image](https://fabricate.hackclub-assets.com/99f3d6a340d49860d166fbfdaf934f0a0e50592b985cff307a3425f60527e3b2/image-png/a4ddd8e6-b741-4a4a-b79b-52e52aa2ad8c.png)
Then I cut the portion
![image](https://fabricate.hackclub-assets.com/aed222caf77ad7810fa7f9b7ce1f8bcab617e639965b3e7edbce9f583539a545/image-png/cbfa7adf-fd74-4dff-a822-e72ee967ba9f.png)
Added the color scheme
![image](https://fabricate.hackclub-assets.com/dae469acbf1deb98e58f6c9d810d5ff1b83d8a26084b337c936afba3e3f2f1cc/image-png/d511c28f-e18b-427b-989b-19a3d713c4a2.png)
Made Holes for the screws,
![image](https://fabricate.hackclub-assets.com/619c7a49c0d45931195d856a1371213d624c6b7bb06a89e3f32a43f618d865e7/image-png/45af7d37-d9d3-4090-9d9d-9c344cadcaf0.png)
Added screws.
![image](https://fabricate.hackclub-assets.com/882769d1d44db6986e0b5fffe98402aa87f1cf622bc4c0eb4dbe772d1eb9006b/image-png/ec5fbd69-399d-493e-866f-316f56187313.png)
and done!

#### Time taken- around 2 hours for redoing the case.

**Total time spent: 2h**

# December 21, 2026: Build Completed
<!-- fabricate:entry 7226 -->

After a long time, I have finally completed the build of my keyboard!
It looks very nice and it works!

It took me a lot of time to complete this and although most of it was easy, it was tiring.

First, I thought that since the nrf52840 devboard was not in stock, I thought that I would use a promicro because the pinout is meant to be like that, but then I saw that the supermini had 3 extra pins on the horizontal line which the promicro lacks. So, while waiting for the actual MCU to come, I soldered everything else on.

![](https://fabricate.hackclub-assets.com/9ba180c3365b3a76d94e28a9e2e32482e9e847ed2c5f76e4ffebf1d294fc3562/image-png/image.png)
Halfway done picture of the board.

After this, I soldered on the female socket pins on to the board, but I accidentally soldered it on the opposite side of the board. I tried to desolder without breaking the pins but it felt too risky. I did not have extra sockets and diodes, so, I had to desolder each socket and diode and resolder them on a new board. Talk about redundancy.

![](https://fabricate.hackclub-assets.com/decb1056d74e01e72fe911931ed544c14735b13df7e1638bf2bc7f737a8c0cf7/image-png/image.png)

By this time, my supermini arrived and even though I did not want to, I soldered it onto the PCB directly.

I then assembled everything without the case on the PCB.

![](https://fabricate.hackclub-assets.com/c1ce3f4c172e1d2aef5033033c9f945d1212879a719db0ee18bbe3015609a793/image-png/image.png)

The keyboard was working fine on USB. I tested with bluetooth on battery, but the supermini seems to be defective. I tested out BT only mode by using my wall charger as a power source, and it worked perfectly! But, still it does not work on battery. I guess you could call it a semi wireless build?

After this, my case arrived.

The plate was PLA and base was PETG. The PETG warped from the inside even though I had accounted for tolerances.

Anyways, the PCB did not go into the base by a very small margin, almost 0.2 or 0.3 mm. Sad.

![](https://fabricate.hackclub-assets.com/1a3f6d2a6479292c1481fd60b42889ca24401f7252a9450d03b549b1bbbf977b/image-png/image.png)

After this, I sanded the inner wall a bit on both sides and finished the build.

So, after almost 6 months, the build is complete!

![](https://fabricate.hackclub-assets.com/806945a12321e36c00b0ad2baf76ce0e20a15f73021b6efcd6c962812a2e5072/image-png/image.png)

Some minor issues I found-
The down arrow and right arrow key have the same mapping so they work as one singular key. This was a mistake I made in the schematic itself, it cannot be fixed unless the pcb is changed. the firmware can help if arrow keys are needed by mapping it somewhere else.
There is some problem with the keyboard working on battery, I have tried many solutions, but none work. I think this is a manufacturing defect of the mcu board itself.
BT mode works, but needs a wall charger for power as battery does not work. (I have used two different batteries to test)

**Total time spent: 8h 30m**
