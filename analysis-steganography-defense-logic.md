Analysis: Defence Strategies Against Targeted Attacks Using Image Concealment (Steganography)
​1. Structural Understanding of the Attack
​We examined a technique whereby attackers conceal fragments of malware within the least significant bits (LSBs) of seemingly harmless image data (such as wallpapers) in order to evade detection by security measures (such as antivirus software and firewalls).
In this attack, the image itself is merely a ‘fragment of data’ and possesses no executable capability on its own.
​2. The Importance of the ‘Reconstruction Blueprint’
​For the attack to succeed, the following processes must occur within the targeted PC:
​Extract specific bits from the image.
​Combine the extracted fragments in a specific order to reconstruct the executable file.
​Execute the reconstructed binary.
​This ‘instruction manual for assembling the scattered components (blueprint/loader)’ is the very core of the attack.
​3. Optimal Defence Points (Choke Points)
​Inspecting all image data to identify hidden bits is inefficient from the perspectives of computational cost and false positives.
The most efficient defence strategy is to use monitoring tools such as EDR (Endpoint Detection and Response) to detect and block ‘actions that attempt to combine fragmented data and convert it into executable instructions (execution of the blueprint)’.
No matter how many components (bits) are assembled, if the logic (blueprint) required to assemble them is neutralised, the attack cannot physically succeed.
4. Conclusion
Even in the case of attacks exploiting trusted channels, such as images in official emails, it is believed that a defence approaching Zero Trust can be achieved by monitoring and restricting the interface—the ‘reconstruction and execution commands’ from the application to the system.

DeepLで翻訳しました (https://dee.pl/apps)
