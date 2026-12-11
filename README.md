# Design-of-FIR-Filters-using-Hamming-window
#          DESIGN OF FIR DIGITAL FILTERS USING HAMMING WINDOW
# AIM: 
          
  To generate design of FIR digital filters using Hamming Window using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for LPF,HPF,BPF, BSF
```scilab

clc;
clear;
close;

N = 31;
[wft,wfm,fr] = wfir('lp',N,[0.2 0],'hm',[0 0]);

plot(fr,wfm);
xlabel("Normalized Frequency");
ylabel("Magnitude");
title("FIR Low Pass Filter using Hamming Window");
xgrid();
```

```scilab

clc;
clear;
close;

N = 31;
[wft,wfm,fr] = wfir('hp',N,[0.2 0],'hm',[0 0]);

plot(fr,wfm);
xlabel("Normalized Frequency");
ylabel("Magnitude");
title("FIR High Pass Filter using Hamming Window");
xgrid();
```

```scilab

clc;
clear;
close;

N = 31;
[wft,wfm,fr] = wfir('bp',N,[0.1 0.3],'hm',[0 0]);

plot(fr,wfm);
xlabel("Normalized Frequency");
ylabel("Magnitude");
title("FIR Band Pass Filter using Hamming Window");
xgrid();
```
```scilab

clc;
clear;
close;

N = 31;
[wft,wfm,fr] = wfir('sb',N,[0.1 0.3],'hm',[0 0]);

plot(fr,wfm);
xlabel("Normalized Frequency");
ylabel("Magnitude");
title("FIR Band Stop Filter using Hamming Window");
xgrid();
```



# OUTPUT for LPF,HPF,BPF, BSF

#output for lpf:

<img width="775" height="610" alt="image" src="https://github.com/user-attachments/assets/78d9fb38-3106-49e0-a6c2-a1fee17d0d5b" />

#output for hpf:

<img width="757" height="600" alt="image" src="https://github.com/user-attachments/assets/a17520b4-17dc-402d-b5a7-b0d3c5b15176" />

#output for bpf:

<img width="757" height="612" alt="image" src="https://github.com/user-attachments/assets/9a04943f-92c9-48be-bb9c-bdea4ff9b184" />

#output for bsf:

<img width="762" height="597" alt="image" src="https://github.com/user-attachments/assets/8a9d7b2f-e12c-4465-b5d3-00fa695244ef" />

# RESULT
Thus, FIR Low Pass, High Pass, Band Pass and Band Stop filters were successfully designed using the Hamming Window method in SCILAB, and their frequency responses were obtained.
