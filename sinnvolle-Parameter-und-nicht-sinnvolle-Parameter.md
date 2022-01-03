Parameter unnötig (außer für sownscaling UHD to HD):

```correct-downscaling=yes
linear-downscaling=yes
sigmoid-upscaling=yes
scale-antiring=0.6 # luma upscale deringing
dscale-antiring=0.6 # luma downscale deringing
cscale-antiring=0.5 # chroma upscale deringing```


Sinnvolle Parameter und was sie tun:

dither=error-diffusion # Achtung, erzeugt hohe Last
#besser:
dither=fruit #deutlich weniger Last, bei vergleichbarem ERgebnis