## ADHESIVE SYSTEM
> **Construction of a plasmid** They constructed a pET28a-cfaC-mfp5-1([BBa_K3755011](http://parts.igem.org/Part:BBa_K3755011)) plasmid and a pET28a-mfp5-2-cfaN([BBa_K3755012](http://parts.igem.org/Part:BBa_K3755012)) plasmid(Fig.1a, Fig.1b) , expressing in E.coli. They linearized the pET28a backbone and gene segment to do the homologous recombination. The agarose gel electrophoresis of Mfp5-2-CfaN and CfaC-Mfp5-1 are shown in Fig.1c, linearized pET28a is shown in Fig.1d.

![image](https://github.com/gemmms/Codeassigment/assets/132361336/3f526da8-4900-448b-ae0a-979a9aa5e53a)

>**Extraction of mussel protein**
>>**Explore the induction conditions of mfp5-1**: Before protein purification, they decided to explore the proper induction conditions. So they made two control groups and four experimental groups. In Fig.2, they could find that mfp5-1 was successfully expressed in four groups since there was an obvious band between 15-20 kDa compared with blank control(Blank BL21(DE3)) and negative control(Before induction).
Notably, there was a slight band in the negative control(Before induction). They inferred that leaked expression of mfp5-1 might happen in the negative control.

![image](https://github.com/gemmms/Codeassigment/assets/132361336/98b8f1a2-9fcd-4f57-bdd7-77e1d4b63aca)


>>**Purification of mfp5-1**: They ran SDS-PAGE after each mfp5-1 purification. Fig.3a is the results of their first purification. It was obvious that a great amount of mfp5-1 was expressed in BL21 (compared samples before induction and after induction), and it totally dissolved in the lysis buffer. After elution, they got purified mfp5-1, but some mfp5-1 still remained on nickel medium. Since Fig.3a lacked flow through and washing samples, they did another purification, which was Fig.3b.
Fig.3a almost shows the same results as Fig.3a. They could find the band of mfp5-1 in flow-through, indicating that the amount of mfp5-1 had saturated nickel medium. Moreover, low concentration imidazole could elute some mfp5-1 as well.
They found there was an unexpected band between 20-25 kDa in washing and elution samples(Fig.3b), which is not shown in Fig.3a. It may be caused by the nickel medium since they used it to purify mfp5-2 before purification of mfp5-1 and did not clear it totally. The band of mfp5-2 is actually between 20-25 kDa.

![image](https://github.com/gemmms/Codeassigment/assets/132361336/d665277d-5399-435f-a926-ef6868027882)

>>**Purification of mfp5-2** The protocol of mfp5-2 purification is the same as mfp5-1 purification since they share almost the same features except for molecular weight. They can find the band of mfp5-2(Fig.4) between 20-25 kDa, suggesting the successful expression of mfp5-2. However, an unexpected band between 15-20 kDa shows in many samples, including after induction, supernatant, washing and elution. It did not result from nickel medium since the band also occurred after induction and supernatant samples. So they inferred that mfp5-2 might break in half during expression since it is a fusion protein made up of two repeats of mfp5-1.

![image](https://github.com/gemmms/Codeassigment/assets/132361336/8787c179-7c20-4a2b-92a1-eca652ef3fe1)


## HYDROGEL SYSTEM
Gelatin-methacryloyl(GelMA) is prepared by adding acrylic anhydride to the gelatin solution. GelMA with different degrees of methacryloyl modification is tested by Nuclear Magnetic Resonance Spectroscopy-1H(NMR-1H). They could identify the functional group by the chemical shift(Fig.7a) and judge the degrees of methacryloyl modification in terms of the relative integral of characteristic peak(Fig.7b)
![image](https://github.com/gemmms/Codeassigment/assets/132361336/f8870afc-079a-4525-b7ac-2d93b98bb611)
> **Mechanical test of hydrogel + Mfp**: The mussel mucin +GELMA system produced a stronger adhesion than GELMA hydrogel alone, which is increased by 36.2% compared with GelMA alone and increased by about 260.8% compared to mussel mucin alone.

> **Cell survival test**: Live/dead staining with FDA and PI
They used FDA( Fluorescein diacetate)/PI(Propidium Iodide) to count the living and dead data of cells and identify the death rate of cells. Under the fluorescence microscope, living cells are dyed green(Fig.11a) and dead cells are dyed red(Fig.11b), and the FDA/PI can enter the hydrogel and dye the cells.

![image](https://github.com/gemmms/Codeassigment/assets/132361336/f2fecd7d-966b-4a2c-8505-24f3e371a3a1)

## STRESS-SENSITIVE REGULATION SYSTEM

> **Overexpressing Piezo1.1** : They firstly transfected the Piezo1.1 plasmid into HEK293 cells to test its expression productivity by red fluorescence and examined cells' morphology. 

![image](https://github.com/gemmms/Codeassigment/assets/132361336/9a5bddfb-cf41-4329-8717-f5f04c95b029)

> **Cotransfection of pEGFP-GCaMP and Piezo1.1**: After getting a proper GCaMP plasmid, they firstly test the productivity of GCaMP and Piezo1.1. They tried different cotransfection conditions and found the best concentration of Lipofectamine 2000 reagent and plasmid.


![image](https://github.com/gemmms/Codeassigment/assets/132361336/731a2329-584e-49d5-89e9-a1f0c269e15e)


> **Construction of pGL4.30-GFP**:  In their application scenario, the activation of Piezo1.1 will cause the influx of calcium ions, then the influx of calcium ions should be able to activate another plasmid, on which an NFAT-RE and Pmin ([BBa_K3755014](http://parts.igem.org/Part:BBa_K3755014))are placed. They simply change the gene module after the Pmin to get a different function. In this part, they inserted an EGFP gene after the Pmin(Fig.20a), and use two kinds of fluorescence to colocalize the cells. Similarly, they got the pGL4.30 by linearizing the backbone pGL4.30 and EGFP.

![image](https://github.com/gemmms/Codeassigment/assets/132361336/b7598d85-7ae2-4d58-87e8-3da938ea929d)


> **Activating the pathway in the hydrogel** : They encapsulated cells into hydrogels and applied force to the hydrogel. They want to prove the hydrogel can be a medium for mechanical conduction. Finally, they observe the fluorescent signal of the green channel(Fig.23a) and a good colocalization of two kinds of fluorescent signals(Fig.23b, Fig.23c).


![image](https://github.com/gemmms/Codeassigment/assets/132361336/416b3906-f8d1-4bf8-88e3-a092219722b9)





## DRUG RELEASE SYSTEM

> **Drug choices** : They interviewed some experts and looked through papers to identify some drugs that are beneficial to bone repair, they collected these data and compiled them into the following table:
![image](https://github.com/gemmms/Codeassigment/assets/132361336/6508cf9e-0ff9-4fc8-b6c1-9f2f2a6040e0)
> **Drug release experiment** : 
 In this part, they cooperate with CSU_China to do a drug release experiment. They encapsulated insulin into alginate hydrogel and measured its release rate. The insulin-releasing experiment is measured by Enzyme-Linked Immunosorbent Assay(ELISA). The data collected from the experiment helped us to correct the releasing math model. They made a solution of alginate and insulin in a DMEM culture medium, with an insulin concentration of 80ng/ml. After crosslinking, the hydrogel was merged into the DMEM culture medium and they test the insulin concentration in the medium in the following five days. The data is plotted as Fig.24 and this data helped us to correct their modeling.

![image](https://github.com/gemmms/Codeassigment/assets/132361336/1c030488-a722-4433-951f-5f7d5ab7b402)
 