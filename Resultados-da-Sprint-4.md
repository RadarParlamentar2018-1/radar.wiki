## 1 Retrospectiva da _Sprint_
Os integrantes analisaram as classes e escolheram a que queriam refatorar aplicando as técnicas de Clean Code e Solid. Todos os integrantes aplicaram as técnicas de refatoração, para facilitar o tracking foi definido que o comentário dos commits deveriam ter o # da issue para poder facilitar a visualização de quem aplicou qual técnica em qual arquivo.
Algumas técnicas não foram aplicadas devido ao fato da arquitetura do projeto e da tecnologia Python que está sendo utilizada não permitir ou até mesmo não ser algo difundido na comunidade. As técnicas de refatoração foram aplicadas no repositório da equipe de desenvolvimento e não terá um PR para enviar para o repositório oficial.

## 2 Issues da _Sprint_

Segue a lista dos módulos refatorados, em relação a aplicação de técnicas do CLEAN CODE:

* [cron.jobs](https://github.com/RadarParlamentar2018-1/radar/issues/1)
* [analises.analise](https://github.com/RadarParlamentar2018-1/radar/issues/2)
* [importadores.sen](https://github.com/RadarParlamentar2018-1/radar/issues/3)
* [exportadores.exportador_csv_r](https://github.com/RadarParlamentar2018-1/radar/issues/4)
* [analises.genero](https://github.com/RadarParlamentar2018-1/radar/issues/5)
* [analises.grafico](https://github.com/RadarParlamentar2018-1/radar/issues/6)
* [modelagem.utils](https://github.com/RadarParlamentar2018-1/radar/issues/7)
* [importadores.chefes_executivos](https://github.com/RadarParlamentar2018-1/radar/issues/9)
* [importadores.camara_genero.nomes_deputadas_csv](https://github.com/RadarParlamentar2018-1/radar/issues/10)
* [importadores.camara_genero.genero_comparativo_partidos](https://github.com/RadarParlamentar2018-1/radar/issues/11)
* [importadores.cdep ](https://github.com/RadarParlamentar2018-1/radar/issues/12)
* [importadores.camara_genero.num_genero_legis ](https://github.com/RadarParlamentar2018-1/radar/issues/13)

Em relação a aplicação do SOLID, segue o link dos commits:

* [SRP em importadores do senado](https://github.com/RadarParlamentar2018-1/radar/commit/913a3243c2d907f877261837d8ac35552958f4f7)
* [OCP em importadores](https://github.com/RadarParlamentar2018-1/radar/commit/4e254861786ffddf6ac2fbbad19f4bc1cd7ecac7)
* [SRP na classe Camaraws](https://github.com/RadarParlamentar2018-1/radar/commit/4e254861786ffddf6ac2fbbad19f4bc1cd7ecac7)
* [OCP nos exportadores CSV](https://github.com/RadarParlamentar2018-1/radar/commit/3a071a4f0447a1fa22eeb7d5f5f56c328211909e)
* [SRP em chefes executivos](https://github.com/RadarParlamentar2018-1/radar/commit/1eb0c366c1e03d832b00daec1b6d930635379e09)
* [SRP na classe XmlCMSP](https://github.com/RadarParlamentar2018-1/radar/commit/56033a5d576593d400e2fa906f520e1073dc98ee)