# Desarrollo

## Maquinas virtuales 

Para conseguir este proyecto se tuvo que investigar el uso de maquinas virtuales creadas en la nube, estas contaban con muchos beneficios para los usuarios, al tener un equipo completamente dedicado se  espera poder mejorar en gran manera los tiempo de ejecución de los diferentes algoritmos. 

Para poder crear estas contamos con diferentes servicios aqui te dejo algunos de los principales: 

[* Google cloud](https://cloud.google.com/?utm_source=google&utm_medium=cpc&utm_campaign=latam-MX-all-es-dr-BKWS-all-all-trial-e-dr-1009897-LUAC0010195&utm_content=text-ad-none-any-DEV_c-CRE_512379899402-ADGP_Hybrid%20%7C%20BKWS%20-%20EXA%20%7C%20Txt%20~%20GCP_General-KWID_43700062784667416-kwd-301173107424&utm_term=KW_google%20cloud-ST_Google%20Cloud&gclid=EAIaIQobChMI0crr4dyv9AIVF2pvBB3zBQpNEAAYASAAEgJc_vD_BwE&gclsrc=aw.ds)

[* Alibaba Cloud](https://us.alibabacloud.com/?utm_key=se_1007723047&utm_content=se_1007723047&gclid=EAIaIQobChMIpKTw8dyv9AIVSW5vBB1nVwvwEAAYASAAEgJLM_D_BwE)

[* Digital Ocean](https://www.digitalocean.com/try/developer-brand?utm_campaign=armx_brand_kw_en_cpc&utm_adgroup=digitalocean_exact_exact&_keyword=digital%20ocean&_device=c&_adposition=&utm_content=conversion&utm_medium=cpc&utm_source=google&gclid=EAIaIQobChMI4_eZ9tyv9AIVoGxvBB1dfwZVEAAYAiAAEgJSq_D_BwE)

[* Microsoft Azure](https://azure.microsoft.com/es-mx/free/search/?&ef_id=EAIaIQobChMIlc3Agt2v9AIVC3xvBB2mpQkREAAYASAAEgIn6vD_BwE:G:s&OCID=AID2200215_SEM_EAIaIQobChMIlc3Agt2v9AIVC3xvBB2mpQkREAAYASAAEgIn6vD_BwE:G:s&gclid=EAIaIQobChMIlc3Agt2v9AIVC3xvBB2mpQkREAAYASAAEgIn6vD_BwE)

[* Oracle Cloud](https://www.oracle.com/mx/cloud/)

Después de una prueba y búsqueda de información decidimos trabajos con

1. Google cloud

2. Alibaba Cloud

3. Digital Ocean

Para ver las especificación de las maquinas virtuales [click aqui](https://github.com/JesusBibis/Final_project_multi/wiki/Equipo)

## Valores variables establecidos

Se desarrollaron prueba con todos los equipo dando un enfoque especial en el numero de thread. Para el muestreo de este proyecto se utilizo un rango de 50 a 800 threads aumentando en 50 cada iteración. Este rango fue decidido por experiencias previas trabajando con nuestra equipos computacionales, estas demostraron que al superar 800 threads muchas veces los equipos ya no operaban de manera adecuada y al empezar con 50 fue para disminuir las operaciones a realizar dentro de nuestro muestre al ya tener en mente aumentar el numero de algoritmos.  

## Pruebas con Nube 1

Calculo del tiempo de algoritmo área bajo la curva 

| thread | tiempo |
| ------ | ------ |
| 50	 | 0.3323 |
| 100	 | 0.2566 | 
| 150	 | 0.2401 |
| 200	 | 0.2379 |
| 250	 | 0.235  |
| 300	 | 0.2374 | 
| 350	 | 0.2517 | 
| 400	 | 0.2424 |
| 450	 | 0.2444 |
| 500	 | 0.2477 |
| 550	 | 0.2475 |
| 600	 | 0.2514 |
| 650	 | 0.2541 |
| 700	 | 0.2419 |
| 750	 | 0.2508 |
| 800	 | 0.241  |

Calculo del tiempo del algoritmo conversión de imagen a escala de grises paralelización de medio proceso 

| thread | tiempo |
| ------ | ------ |
| 50	 | 1.792  |
| 100	 | 1.796  |
| 150	 | 1.576  |
| 200	 | 1.782  |
| 250	 | 1.993  |
| 300	 | 1.787  |
| 350	 | 1.792  |
| 400	 | 2.096  |
| 450	 | 1.999  |
| 500	 | 2.01   |
| 550	 | 2.014  |
| 600	 | 1.9    |
| 650	 | 1.68   |
| 700	 | 1.849  |
| 750	 | 1.82   |
| 800	 | 2.085  |


Calculo del tiempo del algoritmo conversión de imagen a escala de grises paralelización completa 

| thread | tiempo |
| ------ | ------ |
| 50	 | 2.334  |
| 100	 | 2.446  |
| 150	 | 2.404  |
| 200	 | 2.412  |
| 250	 | 2.357  |
| 300	 | 2.327  |
| 350	 | 2.593  |
| 400	 | 2.39	  |
| 450	 | 2.617  |
| 500	 | 2.433  |
| 550	 | 2.226  |
| 600	 | 2.14	  |
| 650	 | 2.565  |
| 700	 | 2.702  |
| 750	 | 2.378  |
| 800	 | 2.538  |


Calculo del tiempo del algoritmo para aplicar un blurr a una imagen paralelización de medio proceso 

| thread | tiempo |
| ------ | ------ |
| 50	 | 0.686  |
| 100	 | 0.722  |
| 150	 | 0.752  |
| 200	 | 0.823  |
| 250	 | 0.713  |
| 300	 | 0.743  |
| 350	 | 0.872  |
| 400	 | 0.775  |
| 450	 | 0.744  |
| 500	 | 0.765  |
| 550	 | 0.751  |
|	600	|	0.771|
|	650	|	0.757|
|	700	|	0.761|
|	750	|	0.837|
|	800	|	0.849|


Calculo del tiempo del algoritmo para aplicar un blurr a una imagen paralelización completa 

| thread | tiempo |
| ------ | ------ |
|	50	|	0.734	|
|	100	|	0.768	|
|	150	|	0.868	|
|	200	|	0.82	|
|	250	|	0.88	|
|	300	|	0.832	|
|	350	|	0.774	|
|	400	|	0.858	|
|	450	|	0.756	|
|	500	|	0.765	|
|	550	|	0.849	|
|	600	|	0.837	|
|	650	|	0.795	|
|	700	|	0.884	|
|	750	|	0.832	|
|	800	|	0.865	|

## Pruebas con Nube 2

Calculo del tiempo de algoritmo área bajo la curva 

| thread | tiempo |
| ------ | ------ |
| 50	 | 1.500  |
| 100	 | 1.484  |
| 150	 | 1.486  |
| 200	 | 1.508  |
| 250	 | 1.507  |
| 300	 | 1.520  |
| 350	 | 1.508  |
| 400	 | 1.640  |
| 450	 | 1.644  |
| 500	 | 1.527  |
| 550	 | 1.528  |
| 600	 | 1.715  |
| 650	 | 1.674  |
| 700	 | 1.638  |
| 750	 | 1.533  |
| 800	 | 1.693  |

Calculo del tiempo del algoritmo conversión de imagen a escala de grises paralelización de medio proceso

| thread | tiempo |
| ------ | ------ |
| 50	 | 0.248  |
| 100	 | 0.258  |
| 150	 | 0.301  |
| 200	 | 0.267  |
| 250	 | 0.279  |
| 300    | 0.269  |
| 350	 | 0.297  |
| 400	 | 0.280  |
| 450	 | 0.282  |
| 500	 | 0.280  |
| 550	 | 0.291  |
| 600	 | 0.299  |
| 650	 | 0.302  |
| 700	 | 0.304  |
| 750	 | 0.303  |
| 800	 | 0.312  |

Calculo del tiempo del algoritmo conversión de imagen a escala de grises paralelización completa 

| thread | tiempo |
| ------ | ------ |
| 50	 | 0.321  |
| 100	 | 0.325  |
| 150	 | 0.331  |
| 200	 | 0.339  |
| 250	 | 0.340  |
| 300	 | 0.341  |
| 350	 | 0.344  |
| 400	 | 0.348  |
| 450	 | 0.363  |
| 500	 | 0.370  |
| 550	 | 0.372  |
| 600	 | 0.376  |
| 650	 | 0.385  |
| 700	 | 0.384  |
| 750	 | 0.393  |
| 800	 | 0.395  |

Calculo del tiempo del algoritmo para aplicar un blurr a una imagen paralelización de medio proceso 

| thread | tiempo |
| ------ | ------ |
| 50	 | 0.268  |
| 100	 | 0.277  |
| 150	 | 0.279  |
| 200	 | 0.273  |
| 250	 | 0.289  |
| 300	 | 0.283  |
| 350	 | 0.291  |
| 400	 | 0.371  |
| 450	 | 0.289  |
| 500	 | 0.304  |
| 550	 | 0.302  |
| 600	 | 0.311  |
| 650	 | 0.308  |
| 700	 | 0.309  |
| 750	 | 0.328  |
| 800	 | 0.329  |

Calculo del tiempo del algoritmo para aplicar un blurr a una imagen paralelización completa 

| thread | tiempo |
| ------ | ------ |
| 50	 | 0.306  |
| 100	 | 0.293  |
| 150	 | 0.286  |
| 200	 | 0.298  |
| 250	 | 0.312  |
| 300	 | 0.309  |
| 350	 | 0.309  |
| 400    | 0.319  |
| 450	 | 0.312  |
| 500	 | 0.322  |
| 550	 | 0.332  |
| 600	 | 0.34   |
| 650	 | 0.341  |
| 700	 | 0.347  |
| 750	 | 0.35   |
| 800	 | 0.36   |

## Prueba con Nube 3

Calculo del tiempo de algoritmo área bajo la curva 

| thread | tiempo |
| ------ | ------ |
| 50	 | 0.336  |
| 100	 | 0.340  |
| 150	 | 0.346  |
| 200	 | 0.354  |
| 250	 | 0.355  |
| 300	 | 0.356  |
| 350	 | 0.359  |
| 400	 | 0.363  |
| 450	 | 0.378  |
| 500	 | 0.385  |
| 550	 | 0.387  |
| 600	 | 0.391  |
| 650	 | 0.400  |
| 700	 | 0.399  |
| 750	 | 0.408  |
| 800    | 0.410  |

Calculo del tiempo del algoritmo conversión de imagen a escala de grises paralelización de medio proceso

| thread | tiempo |
| ------ | ------ |
| 50     | 0.236  |
| 100	 | 0.246  |
| 150	 | 0.289  |
| 200    | 0.255  |
| 250	 | 0.267  |
| 300	 | 0.257  |
| 350	 | 0.285  |
| 400	 | 0.268  |
| 450	 | 0.270  |
| 500	 | 0.268  |
| 550 	 | 0.279  |
| 600	 | 0.287  |
| 650	 | 0.290  |
| 700	 | 0.292  |
| 750	 | 0.291  |
| 800	 | 0.300  |

Calculo del tiempo del algoritmo conversión de imagen a escala de grises paralelización completa 

| thread | tiempo |
| ------ | ------ |
| 50	 | 0.187  |
| 100	 | 0.191  |
| 150	 | 0.197  |
| 200	 | 0.205  |
| 250	 | 0.206  |
| 300	 | 0.207  |
| 350	 | 0.21   |
| 400	 | 0.214  |
| 450	 | 0.229  |
| 500	 | 0.236  |
| 550	 | 0.238  |
| 600	 | 0.242  |
| 650	 | 0.251  |
| 700	 | 0.25   |
| 750	 | 0.259  |
| 800	 | 0.261  |

Calculo del tiempo del algoritmo para aplicar un blurr a una imagen paralelización de medio proceso 

| thread | tiempo |
| ------ | ------ |
| 50	 | 0.285  |
| 100	 | 0.294  |
| 150	 | 0.296  |
| 200	 | 0.29   |
| 250	 | 0.306  |
| 300	 | 0.3    |
| 350	 | 0.308  |
| 400	 | 0.388  |
| 450	 | 0.306  |
| 500	 | 0.321  |
| 550	 | 0.319  |
| 600	 | 0.328  |
| 650	 | 0.325  |
| 700	 | 0.326  |
| 750	 | 0.345  |
| 800	 | 0.346  |

Calculo del tiempo del algoritmo para aplicar un blurr a una imagen paralelización completa 

| thread | tiempo |
| ------ | ------ |
| 50	 | 0.327  |
| 100	 | 0.314  |
| 150	 | 0.307  |
| 200	 | 0.319  |
| 250	 | 0.333  |
| 300	 | 0.33   |
| 350	 | 0.33   |
| 400	 | 0.34   |
| 450	 | 0.333  |
| 500	 | 0.343  |
| 550	 | 0.353  |
| 600	 | 0.361  |
| 650	 | 0.362  |
| 700	 | 0.368  |
| 750	 | 0.371  |
| 800	 | 0.381  |

## Prueba con Computadora 1

Calculo del tiempo de algoritmo área bajo la curva 

| thread | tiempo |
| ------ | ------ |
| 50     | 0.192  | 
| 100    | 0.16   |
| 150    | 0.158  |
| 200    | 0.179  |
| 250    | 0.171  |
| 300    | 0.158  |
| 350    | 0.142  |
| 400    | 0.131  |
| 450    | 0.134  |
| 500    | 0.137  |
| 550    | 0.146  |
| 600    | 0.137  |
| 650    | 0.152  |
| 700    | 0.146  |
| 750    | 0.136  |
| 800    | 0.136  |

Calculo del tiempo del algoritmo conversión de imagen a escala de grises paralelización de medio proceso

| thread | tiempo |
| ------ | ------ |
| 50     | 4.968  |
| 100    | 4.802  |
| 150    | 4.762  |
| 200    | 4.541  |
| 250    | 4.743  |
| 300    | 4.491  |
| 350    | 4.551  |
| 400    | 4.933  |
| 450    | 4.502  |
| 500    | 4.54   |
| 550    | 4.459  |
| 600    | 4.757  |
| 650    | 4.591  |
| 700    | 4.963  |
| 750    | 4.522  |
| 800    | 4.992  |

Calculo del tiempo del algoritmo conversión de imagen a escala de grises paralelización completa 

| thread | tiempo |
| ------ | ------ |
| 50     | 5.841  |
| 100    | 6.076  |
| 150    | 5.898  |
| 200    | 5.919  |
| 250    | 6.036  |
| 300    | 5.861  |
| 350    | 5.825  |
| 400    | 6.512  |
| 450    | 5.834  |
| 500    | 6.942  |
| 550    | 6.484  |
| 600    | 6.367  |
| 650    | 5.964  |
| 700    | 6.661  |
| 750    | 5.899  |
| 800    | 6.537  |

Calculo del tiempo del algoritmo para aplicar un blurr a una imagen paralelización de medio proceso 

| thread | tiempo |
| ------ | ------ |
| 50     | 1.613  |
| 100    | 1.581  |
| 150    | 1.728  |
| 200	 | 1.658  |
| 250	 | 1.58   |
| 300	 | 1.713  |
| 350	 | 1.756  |
| 400	 | 1.558  |
| 450	 | 1.725  |
| 500	 | 1.561  |
| 550	 | 1.665  |
| 600	 | 1.692  |
| 650	 | 1.626  |
| 700	 | 1.701  |
| 750	 | 1.587  |
| 800	 | 1.784  |
Calculo del tiempo del algoritmo para aplicar un blurr a una imagen paralelización completa 

| thread | tiempo |
| ------ | ------ |
| 50	 | 1.894  |
| 100	 | 1.684  |
| 150	 | 1.807  |
| 200	 | 1.746  |
| 250    | 1.761  |
| 300	 | 1.68   |
| 350	 | 1.739  |
| 400	 | 1.642  |
| 450	 | 1.722  |
| 500	 | 1.631  |
| 550	 | 1.613  |
| 600	 | 1.585  |
| 650	 | 1.583  |
| 700	 | 1.656  |
| 750	 | 1.689  |
| 800	 | 1.581  |

## Prueba con Computadora 2

Calculo del tiempo de algoritmo área bajo la curva 

| thread | tiempo |
| ------ | ------ |
|	50	|	1.13	|
|	100	|	0.922	|
|	150	|	0.911	|
|	200	|	0.907	|
|	250	|	0.928	|
|	300	|	0.923	|
|	350	|	0.924	|
|	400	|	0.915	|
|	450	|	0.923	|
|	500	|	0.919	|
|	550	|	0.929	|
|	600	|	0.919	|
|	650	|	0.932	|
|	700	|	0.936	|
|	750	|	0.935	|
|	800	|	0.94	|

Calculo del tiempo del algoritmo conversión de imagen a escala de grises paralelización de medio proceso

| thread | tiempo |
| ------ | ------ |
|	50	|	4.153	|
|	100	|	4.207	|
|	150	|	4.184	|
|	200	|	3.747	|
|	250	|	4.219	|
|	300	|	4.217	|
|	350	|	4.183	|
|	400	|	3.9	|
|	450	|	4.209	|
|	500	|	4.233	|
|	550	|	4.22	|
|	600	|	4.305	|
|	650	|	4.215	|
|	700	|	4.234	|
|	750	|	4.174	|
|	800	|	4.224	|

Calculo del tiempo del algoritmo conversión de imagen a escala de grises paralelización completa 

| thread | tiempo |
| ------ | ------ |
|	50	|	5.676	|
|	100	|	5.578	|
|	150	|	5.781	|
|	200	|	5.733	|
|	250	|	5.685	|
|	300	|	5.648	|
|	350	|	5.714	|
|	400	|	5.717	|
|	450	|	5.751	|
|	500	|	5.609	|
|	550	|	5.638	|
|	600	|	5.732	|
|	650	|	5.802	|
|	700	|	5.735	|
|	750	|	5.699	|
|	800	|	5.718	|

Calculo del tiempo del algoritmo para aplicar un blurr a una imagen paralelización de medio proceso 

| thread | tiempo |
| ------ | ------ |
|	50 |	1.946	|
|	100 |	1.983	|
|	150 |	1.964	|
|	200 |	1.978	|
|	250 |	1.992	|
|	300 |	1.882	|
|	350 |	1.969	|
|	400 |	1.987	|
|	450 |	1.97	|
|	500 |	1.956	|
|	550 |	1.978	|
|	600 |	1.98	|
|	650 |	1.992	|
|	700 |	1.985	|
|	750 |	1.994	|
|	800 |	2.003	|
 
#### Calculo del tiempo del algoritmo para aplicar un blurr a una imagen paralelización completa 

| thread | tiempo |
| ------ | ------ |
|	50	|	2.283	|
|	100	|	2.413	|
|	150	|	2.348	|
|	200	|	2.347	|
|	250	|	2.344	|
|	300	|	2.196	|
|	350	|	2.342	|
|	400	|	2.323	|
|	450	|	2.342	|
|	500	|	2.366	|
|	550	|	2.315	|
|	600	|	2.298	|
|	650	|	2.288	|
|	700	|	2.368	|
|	750	|	2.427	|
|	800	|	2.417	|

## Prueba con Computadora 3

Calculo del tiempo de algoritmo área bajo la curva 

| thread | tiempo |
| ------ | ------ |
|	50	|	0.174	|
|	100	|	0.156	|
|	150	|	0.122	|
|	200	|	0.125	|
|	250	|	0.124	|
|	300	|	0.115	|
|	350	|	0.170	|
|	400	|	0.123	|
|	450	|	0.115	|
|	500	|	0.122	|
|	550	|	0.116	|
|	600	|	0.123	|
|	650	|	0.124	|
|	700	|	0.119	|
|	750	|	0.119	|
|	800	|	0.122	|

Calculo del tiempo del algoritmo conversión de imagen a escala de grises paralelización de medio proceso

| thread | tiempo |
| ------ | ------ |
|	50	|	2.090	|
|	100	|	2.181	|
|	150	|	2.423	|
|	200	|	2.100	|
|	250	|	2.198	|
|	300	|	2.102	|
|	350	|	2.202	|
|	400	|	2.300	|
|	450	|	2.084	|
|	500	|	2.072	|
|	550	|	2.176	|
|	600	|	2.281	|
|	650	|	2.101	|
|	700	|	2.091	|
|	750	|	2.226	|
|	800	|	2.132	|

Calculo del tiempo del algoritmo conversión de imagen a escala de grises paralelización completa 

| thread | tiempo |
| ------ | ------ |
|	50	|	2.998	|
|	100	|	3.015	|
|	150	|	3.008	|
|	200	|	3.184	|
|	250	|	3.162	|
|	300	|	3.014	|
|	350	|	3.029	|
|	400	|	3.157	|
|	450	|	3.209	|
|	500	|	3.201	|
|	550	|	3.024	|
|	600	|	3.056	|
|	650	|	4.001	|
|	700	|	4.014	|
|	750	|	4.309	|
|	800	|	4.163	|

Calculo del tiempo del algoritmo para aplicar un blurr a una imagen paralelización de medio proceso 

| thread | tiempo |
| ------ | ------ |
|	50	|	0.863	|
|	100	|	0.903	|
|	150	|	0.912	|
|	200	|	0.871	|
|	250	|	0.919	|
|	300	|	0.879	|
|	350	|	0.944	|
|	400	|	0.933	|
|	450	|	0.932	|
|	500	|	0.999	|
|	550	|	0.897	|
|	600	|	0.924	|
|	650	|	0.928	|
|	700	|	0.967	|
|	750	|	0.923	|
|	800	|	0.884	|

#### Calculo del tiempo del algoritmo para aplicar un blurr a una imagen paralelización completa 

| thread | tiempo |
| ------ | ------ |
|	50	|	1.095	|
|	100	|	1.115	|
|	150	|	1.069	|
|	200	|	1.031	|
|	250	|	1.071	|
|	300	|	1.124	|
|	350	|	1.079	|
|	400	|	0.97	|
|	450	|	1.06	|
|	500	|	1.024	|
|	550	|	1.066	|
|	600	|	1.125	|
|	650	|	1.126	|
|	700	|	1.034	|
|	750	|	1.09	|
|	800	|	1.037	|

## Prueba con Computadora 4

Calculo del tiempo de algoritmo área bajo la curva 

| thread | tiempo |
| ------ | ------ |
|	50	|	0.287	|
|	100	|	0.258	|
|	150	|	0.286	|
|	200	|	0.236	|
|	250	|	0.2	|
|	300	|	0.238	|
|	350	|	0.203	|
|	400	|	0.202	|
|	450	|	0.188	|
|	500	|	0.195	|
|	550	|	0.197	|
|	600	|	0.23	|
|	650	|	0.233	|
|	700	|	0.277	|
|	750	|	0.22	|
|	800	|	0.246	|

Calculo del tiempo del algoritmo conversión de imagen a escala de grises paralelización de medio proceso

| thread | tiempo |
| ------ | ------ |
|	50	|	2.19	|
|	100	|	2.281	|
|	150	|	2.523	|
|	200	|	2.2	|
|	250	|	2.298	|
|	300	|	2.202	|
|	350	|	2.302	|
|	400	|	2.4	|
|	450	|	2.184	|
|	500	|	2.172	|
|	550	|	2.276	|
|	600	|	2.381	|
|	650	|	2.201	|
|	700	|	2.191	|
|	750	|	2.326	|
|	800	|	2.232	|

Calculo del tiempo del algoritmo conversión de imagen a escala de grises paralelización completa 

| thread | tiempo |
| ------ | ------ |
|	50	|	3.098	|
|	100	|	3.115	|
|	150	|	3.108	|
|	200	|	3.284	|
|	250	|	3.262	|
|	300	|	3.114	|
|	350	|	3.129	|
|	400	|	3.257	|
|	450	|	3.309	|
|	500	|	3.301	|
|	550	|	3.124	|
|	600	|	3.156	|
|	650	|	4.101	|
|	700	|	4.114	|
|	750	|	4.409	|
|	800	|	4.263	|

Calculo del tiempo del algoritmo para aplicar un blurr a una imagen paralelización de medio proceso 

| thread | tiempo |
| ------ | ------ |
|	50	|	0.984	|
|	100	|	1.024	|
|	150	|	1.033	|
|	200	|	0.992	|
|	250	|	1.04	|
|	300	|	1	|
|	350	|	1.065	|
|	400	|	1.054	|
|	450	|	1.053	|
|	500	|	1.12	|
|	550	|	1.018	|
|	600	|	1.045	|
|	650	|	1.049	|
|	700	|	1.088	|
|	750	|	1.044	|
|	800	|	1.005	|

Calculo del tiempo del algoritmo para aplicar un blurr a una imagen paralelización completa 

| thread | tiempo |
| ------ | ------ |
|	50	|	1.195	|
|	100	|	1.215	|
|	150	|	1.169	|
|	200	|	1.131	|
|	250	|	1.171	|
|	300	|	1.224	|
|	350	|	1.179	|
|	400	|	1.07	|
|	450	|	1.16	|
|	500	|	1.124	|
|	550	|	1.166	|
|	600	|	1.225	|
|	650	|	1.226	|
|	700	|	1.134	|
|	750	|	1.19	|
|	800	|	1.137	|


# Resultados

## Imagen después del algoritmo 

Resultado del algoritmo escala de grises:

<img src="https://github.com/JesusBibis/Final_project_multi/blob/a43773a4ed1cc80162d549e538ac458e71815e57/grises.jpg" width = "250">

Resultado del algoritmo blurring:

<img src="https://github.com/JesusBibis/Final_project_multi/blob/a43773a4ed1cc80162d549e538ac458e71815e57/blurring.jpg" width = "250">

## Tabla de comparación 

| Equipo        | Algoritmo 1       | Algoritmo 2       | Algoritmo 3       | Algoritmo 4       | Algoritmo 5       |
| --------------| ----------------- | ----------------- | ----------------- | ----------------- | ----------------- |
| Nube 1        | Thread optimo 250 | Thread optimo 150 | Thread optimo 600 | Thread optimo 50  | Thread optimo 50  |
| Nube 1        | Tiempo 0.235      | Tiempo 1.576      | Tiempo 2.14       | Tiempo 0.686      | Tiempo 0.734      |
| Nube 2        | Thread optimo 100 | Thread optimo 50  | Thread optimo 50  | Thread optimo 50  | Thread optimo 150 |
| Nube 2        | Tiempo 1.484      | Tiempo 0.248      | Tiempo 0.321      | Tiempo 0.268      | Tiempo 0.286      |
| Nube 3        | Thread optimo 50  | Thread optimo 50  | Thread optimo 50  | Thread optimo 50  | Thread optimo 150 |
| Nube 3        | Tiempo 0.336      | Tiempo 0.236      | Tiempo 0.187      | Tiempo 0.285      | Tiempo 0.307      |
| Computadora 1 | Thread optimo 400 | Thread optimo 550 | Thread optimo 350 | Thread optimo 400 | Thread optimo 800 |
| Computadora 1 | Tiempo 0.131      | Tiempo 4.459      | Tiempo 5.825      | Tiempo 1.558      | Tiempo 1.581      |
| Computadora 2 | Thread optimo 200 | Thread optimo 200 | Thread optimo 100 | Thread optimo 300 | Thread optimo 300 |
| Computadora 2 | Tiempo 0.907      | Tiempo 3.747      | Tiempo 5.578      | Tiempo 1.882      | Tiempo 2.196      |
| Computadora 3 | Thread optimo 300 | Thread optimo 500 | Thread optimo 50  | Thread optimo 50  | Thread optimo 400 |
| Computadora 3 | Tiempo 0.115      | Tiempo 2.072      | Tiempo 2.998      | Tiempo 0.863      | Tiempo 0.97       |
| Computadora 4 | Thread optimo 450 | Thread optimo 500 | Thread optimo 50  | Thread optimo 50  | Thread optimo 400 |
| Computadora 4 | Tiempo 0.188      | Tiempo 2.172      | Tiempo 3.098      | Tiempo 0.984      | Tiempo 1.07       |

## Datos Finales Algoritmo 1

![img](https://github.com/JesusBibis/Final_project_multi/blob/c0ad67b14ea21f5af0ee4d41465e49c2e8c00a2e/TA1.PNG)

![img](https://github.com/JesusBibis/Final_project_multi/blob/c0ad67b14ea21f5af0ee4d41465e49c2e8c00a2e/TOA1.PNG)

## Datos Finales Algoritmo 2

![img](https://github.com/JesusBibis/Final_project_multi/blob/c0ad67b14ea21f5af0ee4d41465e49c2e8c00a2e/TA2.PNG)

![img](https://github.com/JesusBibis/Final_project_multi/blob/c0ad67b14ea21f5af0ee4d41465e49c2e8c00a2e/TOA2.PNG)

## Datos Finales Algoritmo 3

![img](https://github.com/JesusBibis/Final_project_multi/blob/c0ad67b14ea21f5af0ee4d41465e49c2e8c00a2e/TA3.PNG)

![img](https://github.com/JesusBibis/Final_project_multi/blob/c0ad67b14ea21f5af0ee4d41465e49c2e8c00a2e/TOA3.PNG)

## Datos Finales Algoritmo 4

![img](https://github.com/JesusBibis/Final_project_multi/blob/c0ad67b14ea21f5af0ee4d41465e49c2e8c00a2e/TA4.PNG)

![img](https://github.com/JesusBibis/Final_project_multi/blob/c0ad67b14ea21f5af0ee4d41465e49c2e8c00a2e/TOA4.PNG)

## Datos Finales Algoritmo 5

![img](https://github.com/JesusBibis/Final_project_multi/blob/c0ad67b14ea21f5af0ee4d41465e49c2e8c00a2e/TA5.PNG)

![img](https://github.com/JesusBibis/Final_project_multi/blob/c0ad67b14ea21f5af0ee4d41465e49c2e8c00a2e/TOA5.PNG)

## Conclusión

De acuerdo a los resultados obtenidos podemos concluir que incluso cuando los equipos virtuales poseen características inferiores a las computadoras físicas al ser dedicadas únicamente al procesamiento que es requerido estas dan resultados mejores en cuanto al tiempo que lleva ejecutar una tarea, comparado incluso con una maquina con un sistema operativo similar y en estado reciente de instalación, la interfaz grafica que ofrece este sistema operativo influye en gran medida en los resultados 


