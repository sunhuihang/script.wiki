LDM 是VAE跟diffusion的结合，最典型的应用是stable diffusion。ldm主要为3个部分组成，encode、diffusion、decode，encode+decode就是vae，encode后的 latent上使用diffusion，然后再用decode解码，目的就是在降维的latent空间上进行扩散，降低原本全尺寸diffusion所需的算力。
![image](https://github.com/user-attachments/assets/b6f9a05d-f3de-43d7-a0bb-c08dba5c5e61)

![image](https://github.com/user-attachments/assets/6ae55187-6ac8-4af5-a864-158e2f99b77f)
早期 ，虽然ldm由原尺寸特征转为降维的latent进行上进行diffusion，已经大幅度提升了模型的推理速度，但ldm的推理速度的瓶颈仍然在latent的diffusion上，为了加速该diffusion，出现了使用dpmsolver 来加速采样的方法，其中包含ODE和SDE，目前常用的DDIM就是ODE的一阶情况，效果非常好，而DDPM是SDE的一阶情况。模型训练时 使用DDPM，推理时使用DDIM可以加速推理过程。

此外，还有对于LDM模型进行蒸馏的LCM模型出现，即将diffusion模型进行蒸馏，减小模型参数量，从而提高推理速度，并且发展出来LCM-LoRA 在stable diffusion类的应用上可以即插即用，到这里极大程度降低了推理时diffusion部分的阻碍。
![image](https://github.com/user-attachments/assets/73b95990-e8df-4d00-9480-165802435319)

LCM模型的出现，极大程度的提升了diffusion部分的推理速度，而至此VAE的decode推理时间不在是可以忽视的了，大家发现decode太慢，有人提出了taesd，将decode速度提升了20倍，但也有缺陷，局限:它比较适合生成那种相对来说大色块一些的。使用场景:1.我们最后要的那个图是一个非常完美的，又高清又精细的，但中间我们经常需要出一些Preview，那这个时候我们用 taesd 就可以节省很多时间;2.在一些不要很真实的纹理细节的场景里面。
![image](https://github.com/user-attachments/assets/ef6b8e2a-109e-4442-99a7-d117b9d8ae57)
![image](https://github.com/user-attachments/assets/2169f5dd-1175-4ee7-8243-b8512760f1b4)
![image](https://github.com/user-attachments/assets/18ed35f7-1595-4535-8a1f-788dc1a4933c)
![image](https://github.com/user-attachments/assets/a23ecaac-e3aa-4f21-b12b-7a08344a523a)

模型或者代码逻辑的基础思想，就一个系统里面最慢的节点在哪，就把它解耦出来，不要让它成为整个系统的 block 的点，把其他地方全都异步地去搞就非常简单。LDM加速的发展过程逻辑就是，早期diffusion太慢，先把特征降低再来diffusion，也就是先用vae的encode编码，然后在latent上diffusion再解码。然后再把这个latent上的diffusion给蒸馏，进一步减小模型。然后再把慢的decode部分改为快的taesd。