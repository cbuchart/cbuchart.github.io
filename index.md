---
layout: default
---
## 🖖🏻 Personal Information

- Birthplace: Valencia, Venezuela
- Hometown: Valencia, Spain
- Contact: cbuchart 'at' gmail 'dot' com

### 🔊 Social

- [HeaderFiles](https://headerfiles.com) (blog, Spanish)
- [LinkedIn](https://www.linkedin.com/in/cbuchart/)
- [GitHub](https://github.com/cbuchart)
- [Stack Overflow](https://stackoverflow.com/users/1485885/cbuchart)

## ☕️ About Me

At Avid, I work on [Pro Tools](https://www.avid.com/pro-tools) and provide technical leadership across the Pro Tools teams in charge of the core application, owning music production, post-production, interoperability, editing features, UI/UX. I've participated in multiple projects and features including session import, audio transcription, track markers, support for HiDPI on Windows, a full revamp of the preferences dialog, among others. As part of my Tech Lead role, I work with developers and QA engineers to improve test coverage, automate tests, detect performance regressions, and assess the impact of changes across the application;

One specific area I'm passionate about is performance profiling and code optimization. Performance is a feature, not a nice-to-have. As some specific examples:

- run-time cache for text rendering (10x on 100K+ words, enabling interactive word wrapping),
- improved marker queries (530x for insertion, 370x for paste, 160x for drawing, in sessions at the 32K-marker limit),
- timeline counter (vectorization for Apple Silicon, reduce thread idle time, improving glyph cache, deferred processing of non-critical messages),
- RDP thinning algorithms for automation simplification (12x on a workload containing 200M+ automation breakpoints, with a best case of 1900x),
- RadixTrie for property maps (reducing view-file reading time by 70%) and unique name generation (75x importing 100K+ audio clips),
- session import (about 400x of end-to-end speed up through several improvements for large sessions),
- timeline rendering on Windows (45% less CPU usage through LRU caches, Direct2D batch drawing and improvement of cache keys);

I founded and lead a guild for Performance across Audio Engineering, in charge of performance evaluation, profiling and optimization. The guild also spreads the performance mindset across teams and runs multiple engineering events about optimization. I also drove the creation of Dev Day (an initiative to dedicate 1 day per sprint to non-Product tasks, such as tech-debt, legacy bugs, and nano-hackathons);

In my previous position in the Embedded Team at Wallbox Chargers, I focused on the development of the services running in the chargers (Linux), as well as in the refactoring and migration of legacy components into a micro-services architecture. Additionally, I collaborated with the DevOps and QA Teams in improvements on the GitLab pipeline and other automations;

As part of the software engineering team at STT, my work was centered on the development of applications for motion capture, video processing and 3D scanning, as well as in the design of user interfaces for highly demanding desktop software and mobile applications. I led the development of the video-based motion capture system, optimizing high-speed video recording, integrating Qt and MFC under the same frontend and designing the different analysis tools. At CEIT I focused on the research and development of simulators, medical imaging software and training systems, focusing on GPGPU and algorithm performance;

## 📚 Studies

- PhD in Computer Science. University of Navarra, Spain. Sep. 2006 - Dec. 2010;
  - Mention "Sobresaliente cum laude". PhD Thesis. University of Navarra, Spain. 2010;
- Computer Science, MS. University of Carabobo, Venezuela. May. 2001 - Dec. 2005;
  - "Summa cum laude" honorific mention. Computer Science, MS. University of Carabobo, Venezuela. 2005;
  - Top student in my cohort. Computer Science MS. University of Carabobo, Venezuela. Dec. 2005;
  - Top student in the School of Science and Technology. University of Carabobo, Venezuela. 2001-2002, 2002-2003, 2003-2004, 2004-2005;

## 💻 Working Experience

## 💼 Recent Positions

- Senior Principal Software Engineer, Tech Lead. Audio Team, [Avid](https://www.avid.com), Spain (remote). Since Nov. 2022;
  - Additional team management responsibilities for Pro Tools. Since Sept. 2026;
- Senior C++ Embedded Software Engineer. [Wallbox](https://wallbox.com), Spain. Sep. 2021 - Nov. 2022;
- Operating Systems. Invited Professor. Undergraduate course. [TECNUN](https://tecnun.unav.edu), University of Navarra, Spain. Sep. 2011 - Dec. 2021;
- Senior Software Engineer. [STT Systems](https://www.stt-systems.com), Spain. Feb. 2013 - Sep. 2021;

### 💡 Technical Skills

**Core Technologies:**

- High proficiency in C++ with 20+ years of experience, with extensive production experience through C++17 (familiarity with C++20 through 26);
- Performance profiling (Instruments, Intel VTune, perf), optimization;
- Long experience with Qt and Boost frameworks;

**Development & Tools:**

- Extensive experience in parallel architectures and multi-threading (C++11/17, pthreads);
- Docker, CI/CD pipelines (GitLab), version control systems (Git, SVN), GoogleTest, CMake;

**Programming Languages:**

- C, Python, MATLAB, Objective-C, Bash, Swift;
- Limited or past experience with Java, C#, Visual Basic;

### 🔬 Interests

- Algorithm performance, code optimization, profiling and parallelization;
- Technical leadership and mentoring teams to deliver high-quality software products;
- Human-computer interfaces, user experience, interactive design and natural interfaces;
- Computer graphics: surface reconstruction, volumetric visualization, virtual reality, CAD, computational geometry;

**Other Specialization Areas:**

- Desktop UI development (Qt, MFC);
- Cross-platform development;

**Past Experience:**

- Graphics programming (OpenGL, GLSL, Cg, CUDA);
- Mobile development (Cocoa Touch, Android SDK);
- Web technologies (JavaScript, jQuery, HTML5, CSS3, PHP);

### 📀 Other Recent Projects

_Projects under NDA are not listed here._

- [Saetas](https://apps.apple.com/us/app/saetas/id528417944) is an utility to remind you to pause and pray or consider meaningful thoughts. [Swift, SwiftUI, Codex]. Personal project. 2026.
- [Cycling 2DMA (previously BikeFit by STT Systems)](https://www.stt-systems.com/motion-analysis/2d-optical-motion-capture/cycling-2dma/) is a high speed 2D motion capture application for bike fitting, that provides a quick analysis of the rider’s position and dynamic measures. I was the project manager as well as the developer of user interface (built on Qt), camera acquisition library (PointGrey and IDS), video management (including our own variation of M-JPEG), data analysis and measurement tools. [C++11, Qt5, Boost, PointGrey SDK, OpenCV, XML]. STT, Spain. 2016-2021;
- [iSen](https://www.stt-systems.com/motion-analysis/inertial-motion-capture/isen/). I participated in the design and development of the capture workflow, several plug-ins for video-capture and motion analysis, and the sessions database of this motion analysis tool for STT's IMUs (Inertial Measurement Unit). [C++, Qt5, MFC, Boost, XML, OpenCV, internal libraries]. STT, Spain. 2014-2021;
- Podia Scanner software. Podia is high resolution foot scanner. Podia software comprises all necessary tools to perform accurate measurements. For this, I developed the patients database (see MetaDatabaseUI), the 3D reconstruction module and the measurement tools. Regarding the user interface, I participated in its graphic and interaction design, as well as in its development. [C++11, Qt5, Boost, Eigen, XML, OpenGL 3, GLSL, internal libraries]. STT, Spain. 2013-2021;
- Licentia is a licensing and encryption system to be used by several STT's products. [C++11, OpenSSL, Qt5, Boost, XML]. STT, Spain, 2014-2021;
- Scanner Central Station is a dynamic and highly flexible plug-in architecture for STT's scanners. SCS provides both a common and intuitive front end GUI, and a framework for creating the acquisition drivers. [C++11, Qt5, Boost, OpenGL 3, GLSL, internal libraries]. STT, Spain. 2014-2021;
- ScanStudio is a scanning software suite that unifies different scanner drivers (using Scanner Central Station), post-processing tools and a common models database. It uses a plug-in architecture to allow maximum flexibility and provide developers with a common framework to reduce the development time and guarantee a great integration. ScanStudio is the environment upon which the software of STT's scanners is built. [C++11, Qt5, Boost, internal libraries]. STT, Spain. 2014-2021;
- MeshProcessingLib is a library that provides high-level data structures and algorithms for point cloud and triangle mesh manipulation, including surface reconstruction, registration, filtering and reshaping. [C++, Boost, PCL, OpenMesh, Eigen]. STT, Spain. 2013-2021;
- MetaDabaseUI. At STT I developed a reusable module for database of patients and their individual sessions (scans, motion capture), that can be embedded in any Qt or MFC application as an independent component. This module generates the UI and DB structure from a meta-data file. [C++11, Qt5, XML]. STT, Spain. 2013;

### 💿 Past Relevant Projects

- Analysis software for industrial inspection. The piece to be scanned is analysed from the CAD model in order to guide a laser scanner placed on an industrial robot. After acquisition the data is registered and quality features are automatically measured. STT, Spain. 2014;
- Information and visualization tools for the efficient interaction of the documentation associated to machine-tools. CEIT, Spain. 2012-2013;
- Portable digital X-ray detector. My main role in this project was in the development of the image processing module of the detector. CEIT, Spain. 2012;
- mtReconstructionLib. A surface reconstruction library from unorganized points. This a result of my PhD Thesis, and several modules have been used in other projects such as MaxiPlan. [Temporary link](https://sites.google.com/site/dborro/research/3d-reconstruction);
- Volumetric visualization related projects. Horizontal support to several medical visualization projects of the Simulation Unit of CEIT. [C++, GLSL, OpenGL, CUDA, Cg]. CEIT, Spain. 2008-2013. [Temporary link](https://sites.google.com/site/dborro/research/volumetric-visualization);
- MaxiPlan: a planning and simulation software for maxillofacial surgery. My participation in this project included: volumetric visualization and surface reconstruction in the GPU, user interface, design of surgery planning through 2D interaction. [C++/CLI, Windows Forms, OpenGL, Cg]. CEIT, Spain. 2005-2008;
- viewitLib is a framework developed by CEIT for building medical applications that have a strong visualization work-flow. It includes support for several visualization widgets such as 2D/3D slices and volumetric visualization, it provides a set of commonly used interaction tools and it is easily customizable. It has been used for quickly building of several applications, such as the ones listed in this section. [C++, Qt4, VTK, ITK, OpenGL, GLSL]. CEIT, Spain. 2009-2013;

### ⏮ Previous Positions

- Network Security. Invited Professor. Undergraduate course. TECNUN, University of Navarra, Spain. Sep. 2011 - Jun. 2018;
- Researcher. Applied Mechanics Department, Centro de Estudios e Investigaciones Técnicas de Guipúzcoa, Spain. Sep. 2008 - Feb. 2013;
- PhD Student Researcher. Applied Mechanics Department, Centro de Estudios e Investigaciones Técnicas de Guipúzcoa, Spain. Sep. 2006 - Dec. 2010;
- Computer Science I Teacher Assistant. Undergraduate course. TECNUN, University of Navarra, Spain. Sep. 2007 - Jun. 2010;
- Programmer. Advanced Technologies Department, University of Carabobo, Venezuela. Feb. 2006 - Jun. 2006;
- Operating Systems Teacher Assistant. Undergraduate course. Computer Science School, University of Carabobo, Venezuela. Mar. 2005 - Dec. 2005;
- Systems and Programming Teacher Assistant. Undergraduate course. Mathematics School, University of Carabobo, Venezuela. Jun. 2002 - Mar. 2005;
- Programmer. Liceo Camoruco, Venezuela. Oct. 2000 - Mar. 2006;
- High Performance Computing Laboratory Assistant. Computer Science School, University of Carabobo, Venezuela. Jun. 2004 - Dec. 2005;

### 💾 Other Projects

- Control software for 3D laser scanners for vehicle detection. STT, Spain. 2014;
- Twitter client for Android. [Java, Android SDK, Twitter API]. STT, Spain. 2014;
- NEMESIS: efficient data-mining using a supercomputing system. CEIT, Spain. 2011-2012;
- Training tools for tunneling systems. My main work in this project consisted in the design and modeling of the graphical elements of the simulator. [3dsMax]. CEIT, Spain. 2006-2008;
- UC-geoModel: a synthetic modeling tool of geological media for oil exploration. It was a result of my MS Thesis. [Java, JOGL]. University of Carabobo, Venezuela. 2004-2005;
- EasyCAM: a billing software for a school. [Visual Basic 6, MS Access]. Liceo Camoruco, Venezuela. 2000-2005;
- RegiCAM: a students database for a school. [Visual Basic 6, MS Access]. Liceo Camoruco, Venezuela. 2002-2005;

## 📢 Publications

### 📜 Ph.D. Thesis

- Buchart, C. "Study of parallel techniques applied to surface reconstruction from unorganized and unoriented point clouds". University of Navarra. Dec. 13, 2010. [PDF](https://diglib.eg.org/bitstream/handle/10.2312/8237/buchart.pdf), [results video](https://youtu.be/RyG79RMyuUc). Advisors: Dr. Diego Borro, Dr. Aiert Amundarain;

### 📰 Journals

- Herrera, I., Buchart, C., Aguinaga, I. &amp; Borro, D. "Study of a ray casting technique for the visualization of deformable volumes". IEEE Transactions on Visualization and Computer Graphics. Vol. 20, Issue 11, pp. 1555-1565. Nov. 2014. [DOI](https://dx.doi.org/10.1109/TVCG.2014.2337332);
- Echegaray, G., Herrera, I., Aguinaga, I., Buchart, C. &amp; Borro, D. "A Brain Surgery Simulator". IEEE Computer Graphics and Applications. Vol. 34, Issue 3, pp. 12-18. May-Jun. 2014. [DOI](https://dx.doi.org/10.1109/MCG.2014.43);
- San Vicente, G., Buchart, C., Borro, D. &amp; Celigüeta, J.T. "Maxillofacial surgery simulation using a mass-spring model derived from continuum and the scaled displacement method". International Journal of Computer Assisted Radiology and Surgery. Vol. 4, Issue 1, pp. 89-98. 2009. [DOI](https://dx.doi.org/10.1007/s11548-008-0271-0);
- Buchart, C., Borro, D. &amp; Amundarain, A. "GPU Local Triangulation: an interpolating surface reconstruction algorithm". Computer Graphics Forum, Vol. 27, Issue 3, pp. 807-814. 2008. [DOI](https://dx.doi.org/10.1111/j.1467-8659.2008.01211.x);

### 📘 Books

- Buchart, C. "Study of parallel techniques applied to surface reconstruction from unorganized and unoriented point clouds". ISBN 84-8081-142-0. University of Navarra. Feb. 2011. [Link](https://hdl.handle.net/10171/16385);

### 📄 Book Chapters

- Buchart, C. Amundarain, A. &amp; Borro, D. "3-D surface geometry and reconstruction: Developing concepts and applications", Chapter: "Hybrid surface reconstruction through points consolidation". IGI-Global. Editor: Umesh Chandra Patri. ISBN 14-6660-113-2. 2012. [Link](https://www.igi-global.com/chapter/hybrid-gpu-local-delaunay-triangulation/64386);

### 📽 Conferences

- Buchart, C. "Integrating Qt in Legacy MFC Applications". QtDevCon22. Berlin, Germany. Jun. 13-15, 2022. [Watch it](https://youtu.be/mlEbOcC1GJI);
- Echegaray, G., Herrera, I., Aguinaga, I., Buchart, C. &amp; Borro, D. "Towards a Multimodal Neurosurgery Simulator: Brain Haptic Physical Simulation and Visualization". Proceedings of the XXX Congreso Anual de la Sociedad Española de Ingeniería Biomédica (CASEIB 2012). San Sebastián, Spain. Nov. 19-21, 2012;
- Echegaray, G., Herrera, I., Buchart, C. &amp; Borro, D. "Towards a Multimodal Neurosurgery Simulator: Drilling Simulation and Visualization Using Real Patient Data", Proceedings of the XXIX Congreso Anual de la Sociedad Española de Ingeniería Biomédica (CASEIB 2011), pp. 423-426. Cáceres, Spain. Nov. 16-18, 2011;
- Herrera, I., Buchart, C. &amp; Borro, D. "Preserving coherent illumination in style transfer functions for volume rendering". Proceedings of the Information Visualization Conference (IV'10). London, UK. Jul. 27-29, 2010. [DOI](https://dx.doi.org/10.1109/IV.2010.16);
- Eskudero, I., Sánchez, J., Buchart, C., Borro, D. &amp; García-Alonso, A. "Tracking 3D en GPU Basado en el Filtro de Partículas". Proceedings of the Congreso Español de Informática Gráfica (CEIG'09). San Sebastián, Spain. Sep. 9-11, 2009;
- Buchart, C., San Vicente, G., Amundarain, A. &amp; Borro, D. "Hybrid visualization for maxillofacial surgery planning and simulation". Proceedings of the Information Visualization Conference (IV'09). Barcelona, Spain. Jul. 14-17, 2009. [DOI](https://dx.doi.org/10.1109/IV.2009.98);
- Amundarain, A., Buchart, C., Valero, A., Aguinaga, I. &amp; Matey, L. "Proyección esférica usando la programación en la GPU". Proceedings of the Congreso Español de Informática Gráfica (CEIG'08). Barcelona, Spain. Sep. 3-5, 2008;
- Buchart, C., Borro, D. &amp; Amundarain, A. "GPU Local Triangulation: an interpolating surface reconstruction algorithm". EuroVis'08. Eindhoven, The Netherlands. May 26-28, 2008. [DOI](https://dx.doi.org/10.1111/j.1467-8659.2008.01211.x);
- Hernández, F. &amp; Buchart, C. "Un estudio comparativo entre el método de diferencias finitas tradicional y métodos de diferencias finitas miméticos, aplicados a la ecuación de convección-difusión en una dimensión". Proceedings of the VIII International Congress on Numerical Methods in Engineering and Applied Sciences (CIMENICS 2006). Margarita, Venezuela. Mar. 2006;
- Buchart, C., Reyes, A. &amp; Larrazábal, G. "UC-geoModel: a synthetic modeling tool of geological media for oil exploration". Proceedings of the VIII International Congress on Numerical Methods in Engineering and Applied Sciences (CIMENICS 2006). Margarita, Venezuela. Mar. 2006;

### 🎙 Oral Presentations and Posters

- Buchart, C., Bertelsen, A. &amp; Borro, D. "viewitLib - A framework for the development of software for medical images visualization". Poster Proceedings of the XXX Congreso Anual de la Sociedad Española de Ingeniería Biomédica (CASEIB 2012). San Sebastián, Spain. Nov. 19-21, 2012;
- San Vicente, G., Buchart, C., Borro, D., and Celigüeta, J.T., "Maxillofacial Surgery Simulation using a Mass-Spring Model Derived from Continuum and the Scaled Displacement Method". Poster Proceedings of the 12th Annual Conference of the International Society for Computer Aided Surgery (ISCAS'08). Barcelona, Spain. Jun. 25-28, 2008. [DOI](https://dx.doi.org/10.1007/s11548-008-0203-z);
- Buchart, C., Borro, D. &amp; Amundarain, A., "A GPU interpolating reconstruction from unorganized points". The 34th International Conference in Computer Graphics and Interaction Techniques (ACM SIGGRAPH'07). San Diego, USA. Jul. 31-Aug. 4, 2007. [DOI](https://doi.acm.org/10.1145/1280720.1280730);

### 📃 Technical Papers

- Herrera, I., Buchart, C. and Borro, D., "Adding Refined Isosurface Rendering and Shadow Mapping to vtkGPUVolumeRayCastMapper". The VTK Journal - 2012 January-December Submissions. 2012. [Link](https://hdl.handle.net/10380/3388);

<div>
  <figure>
    <a href="https://scholar.google.com/citations?user=mdybD70AAAAJ">
      <img src="images/gscholar.png" alt="Google Scholar" class="wp-image-947" width="168" height="42"/>
    </a>
  </figure>
</div>

## 📌 Miscellaneous

### 🎫 Courses and Seminars

- ThePowerMBA. ThePower Business School. Jan. 2022 - Oct. 2022. [Certificate](https://verified.sertifier.com/en/verify/50425893615116);
- Training course "GitLab CI - A Complete Hands-On for CI/CD Pipelines & DevOps". 2022. [Certificate](https://www.udemy.com/certificate/UC-0ee63c64-ec11-4aad-887d-d70b1ad0b54e/);
- Research internship at the Universidad Autónoma de Occidente, Cali, Colombia. Sep. 2012;
- Participation in the formative session "MLPR: Programming Techniques in MATLAB". MathWorks, Spain. Apr. 2012;
- Participation in the formative session "Exigencia en la formación del estudiante". University of Navarra, Spain. Dec. 10, 2010;
- Participation in the Investment Readiness Seminar: "Creación de Empresa y Preparación a la Inversión". San Sebastián, Spain. Sep. 19, 26, Oct. 10, 24, 2008;
- NetRiders - Cisco Systems Annual Conference of Networks. Mérida, Venezuela. Jul. 2003;

### 🥇 Acknowledgements and Awards

- Third place in the "IEEE competition - INELECTRA 2006" with the project "UC-geoModel: a synthetic modeling tool of geological media for oil exploration". IEEE Venezuela Section. 2006;
- "Batalla de Carabobo" order in its Third Class for Academic Performance. Government of Carabobo, Venezuela. 2005;
- Participation in the VII Programming South American Conquest by the ACM. Maracaibo, Venezuela. 2003;

### 📋 Backstage

- Member of the Organization Committee of the CASEIB'12. San Sebastián, Spain. 2012;
- Reviewer of CEIG'08, CEIG'09, DYNA, IV'12 and VISAPP'13;
- Member of the Organization Committee of the CEIG'09. San Sebastián, Spain. 2009;
- SIGGRAPH 2007 Student Volunteer. San Diego, USA. Aug. 2007;
- SIGGRAPH 2005 Student Volunteer. Los Angeles, USA. Aug. 2005;
