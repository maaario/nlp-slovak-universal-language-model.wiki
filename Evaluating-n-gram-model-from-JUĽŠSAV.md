1) Download model: https://korpus.sk/prim(2d)6(2e)1(2f)models.html
    - what are the specifics of model variants: https://korpus.sk/prim(2d)6(2e)1.html
2) Install irstlm from https://github.com/irstlm-team/irstlm, follow readme (cmake)
    - download compiled manual, e.g. from [here](http://hermes.fbk.eu/people/bertoldi/teaching/lab_2010-2011/img/irstlm-manual.pdf)
    - example data can be found [here](https://github.com/luispedro/irstlm/tree/master/example)
3) Run `compile-lm prim-6.1-public-vyv.ilm --eval=data --dub=<OOV penalty>` to evaluate perplexity
4) To train model, run `cd irsltm-build/bin; IRSLTM=irsltm-build build-lm.sh -i train.txt -n 3
-o train.ilm.gz -k 5`