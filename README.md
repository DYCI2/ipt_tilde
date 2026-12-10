<div align="center">
  <img src="media/logo.png" alt="ipt~ logo" width="300"/>
</div>

# ipt~

ipt~ is a Max/MSP external object for real-time classification of instrumental playing techniques.

This object loads and runs TorchScript (`.ts`) classification models, enabling low latency inference on CPU and MPS devices. The package also includes `pipo.ipt`, the official PiPo module, which brings the same recognition to MuBu, both in real time and offline.

## 💡 NEW v1.2.4

+ ipt~ is now available on the [Max Package Manager](https://cycling74.com/packages/ipt_tilde): in Max, open the Package Manager and search for "ipt_tilde".
+ Same code as v1.2.2: the version number now matches the Package Manager, which had already published a 1.2.3.

### v1.2.2

+ `pipo.ipt` exposes the class names of the loaded model as the read-only attribute `ipt.classnames`: read it with `[getattr ipt.classnames]`, in `pipo~` as in `mubu.process`.
+ Fixed a crash on Windows when `@window` was set to 0 or below: the window is now at least 1 ms.
+ IPT Overview patch accessible under `Extras` top menu in Max.

## ⚙️ Requirements

+ macOS 11 or later with an Apple Silicon processor (M1 or later — Intel Macs are not supported),
  **or** Windows 10/11 on an x64 CPU with AVX2
+ Max 8.6 or later / Max 9.0.3 or later

## 💾 Installation
+ **From Max:** open the Package Manager, search for "ipt_tilde" and click Install
+ **Or by hand:** download the package from [Releases](https://github.com/DYCI2/ipt_tilde/releases/latest)
+ Unzip it and move the `ipt_tilde` folder into your Max `Packages` folder:
  + macOS: `~/Documents/Max 9/Packages/` (or `Max 8/Packages/`)
  + Windows: `Documents\Max 9\Packages\` (or `Max 8\Packages\`)
+ If an older version is there, delete its `ipt_tilde` folder first
+ Restart Max, then open the help of `ipt~`

## 🎥 Videos & Tutorials

+ [Getting started](https://youtu.be/SyAJ3to0ohM)
+ [How to train your own models](https://youtu.be/VKHeQ4hp29s)
+ [ipt~ recognizing from various instrument](https://youtu.be/w6blETQtTJE)

## 🔗 Related Projects

+ [ipt_recognition](http://github.com/nbrochec/ipt_recognition): train your own playing techniques recognition model
+ [ipt_models](https://github.com/DYCI2/ipt_models): pretrained models (electric guitar, flute, trumpet) and their cards, downloadable from [Hugging Face](https://huggingface.co/nbrochec/ipt_models)
+ [libipt](https://github.com/nbrochec/libipt): the standalone C library behind ipt~, to use it in your own project
+ [IPT VAMP Plugin](https://github.com/Ircam-Partiels/ipt-vamp-plugin/releases/latest) by [pierreguillot](https://github.com/pierreguillot)

## 🧠 About

This project is part of an ongoing research effort into the real-time recognition of instrumental playing techniques for interactive music systems.

If you use this work in your paper, please cite the references listed in [CITATION.md](./CITATION.md), where you will also find our related publications.

## 📜 License and Fundings

This project is released under a CC-BY-NC-4.0 license.

This research is supported by the European Research Council (ERC) as part of the [Raising Co-creativity in Cyber-Human Musicianship (REACH) Project](https://reach.ircam.fr) directed by Gérard Assayag, under the European Union's Horizon 2020 research and innovation program (GA \#883313). 
Funding support for this work was provided by a Japanese Ministry of Education, Culture, Sports, Science and Technology (MEXT) scholarship to Nicolas Brochec. 

## 📇 Contact

Please write to `nicolas.brochec[at]ircam.fr` for any questions, or to share with us project made with ipt~

---

Building from source: [BUILDING.md](./BUILDING.md). Repository internals, threading rules and conventions (for developers, and for LLM agents): [AGENTS.md](./AGENTS.md)
