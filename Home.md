# AnnoTize Wiki

AnnoTize is a general purpose annotation tool designed to annotate STEM documents encoded in HTML5.  
It supports annotation of mathematical formulas expressed in MathML.  

An early version of AnnoTize is presented in the following paper:
> Panzer, L., Schaefer, J.F. (2023). AnnoTize: A Flexible Annotation Tool for Documents with Mathematical Formulae. In: 14th MathUI Workshop 2023 at the 16th Conference on Intelligent Computer Mathematics. CICM 2023. [Paper](https://cicm-conference.org/2023/mathui/mathuiPubs/CICM_2023_paper_9172.pdf)

AnnoTize works on the basis of the standardized framework presented in the following paper:  
> Schaefer, J.F., Kohlhase, M. (2023). Towards an Annotation Standard for STEM Documents. In: Dubois, C., Kerber, M. (eds) Intelligent Computer Mathematics. CICM 2023. Lecture Notes in Computer Science(), vol 14101. Springer, Cham. https://doi.org/10.1007/978-3-031-42753-4_13

The standalone server implementation contained in this GitHub repository initiates a Flask server that provieds the user with an interface to upload a source document as well as configuration files. The tool runs as a local service and is available at: [http://127.0.0.1:5000/](http://127.0.0.1:5000/)

The following wiki provides some basic examples to get you started, as well as an overview of the implementation details.

