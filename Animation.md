To understand the Angular animation system, you need to understand the relationship between the
different building blocks used to define and apply an animation, which can be described like this:
1. Evaluating the data binding expression tells Angular which animation state the host element is assigned to.
2. The data binding target tells Angular which animation target defines CSS styles for the element's state.
5. The state tells Angular which CSS styles should be applied to the element.
6. The transition tells Angular how it should apply CSS styles when evaluating the data binding expression results in a change to the element's state.

![](https://lh5.googleusercontent.com/hT6we28mbeoIaRJaA5QeSe-UMre1PZQtLfETCuM2hVnSrjpB05pHQnLQHnNNwKwPpexP9H6L2-_5ecR5ndRiNwHMtRavBPGFq2HyLj5eH2hmuS37vsbONdBnUHI_7mr_xQl6PI8)

![](https://lh3.googleusercontent.com/uz6bD1sPHuvHZLhYvrx6UzCb_MJnCsudlDI8xmmOiAk5PsdWdJqZWB3oYtnsxJV6aQtws_Qbtnu4pW490dkKsdeHOot7C_P8yJj2fs50ZgY3WFFVnowEZjp7MLoKjN_3rCDeAcw)

#### app.module.ts

![](https://lh3.googleusercontent.com/VTGAw65SaRutfEORXvgCTTAHUAXDpFc5N67yaEtnLxrJBIwhKMExPeQYR_kOF1eiqAnk6f1xHdD_eg480K2Sj7SLXH5fjAwzECSj9zWE3qY3Dk_9E5bUJeI0rh-RNxFpFVCVkCc)

#### table.component.html

![](https://lh6.googleusercontent.com/yAOOg3JEPDfUI9kj98MT_q9c2CColVZCDy3TCBZi3JROvctC-w09DS1p4EQmMWPn_Ny4zyTZfwFK87tvocxGP6QG9yzUVUhnbyhHDn_9ZDDRK2IgM_RoQ6nzWlHZprz1gfb6EO4)

#### Table.component.ts

![](https://lh6.googleusercontent.com/hoWHbTcmKMwirkadLOsfyF5yWwQg7CesQbSB63lgD7YtEp4gIQiVHNIl9yeHaZmwBDHzLT6fr2L72Fy18bIEChMx8kHz1-RQL79NKvybcIqM6_OV1ehw27dHD0PHOpFdg1VSEzA)

![](https://lh3.googleusercontent.com/epHX9FawsjuuBm3RAnHS2ZP4LI-c_vCPqHqSq1c3lXBcCHCf5cWf2jxmfgGYNBQfd5GQmOVvVmv8DCZkm2xH0BnoWxdd0_wfQtOZGHtYRK4bVh4jPaqkUn_VNfYPY6S5t6O8e9w)

#### Table.animations.ts
![](https://lh5.googleusercontent.com/k1567pzip_04DWCKLxNMnqKeW_RdMzVnNWQrCBp5pYOSAESEQFrf7QBgyM28zjqEpFzA39321zdqr315WQBiqb2_Klbsxy4Gay6BelwnIxBY5TL1yMXvAC13CnMOqNv2BL_TEIY)