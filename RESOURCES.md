# MTUOC

MTUOC is an open-source toolkit comprising programs, scripts, and configuration files designed to simplify the training, fine-tuning, integration, and deployment of machine translation systems (both neural and LLM-based). 

The toolkit consists of several modular components, the most prominent being:

## MTUOC-server

A server designed to deploy translation models and handle requests from client applications across multiple protocols. 

Key features include:
- **Automated setup:** Automatically downloads and configures various pre-trained models.
- **User-friendly GUI:** Provides a version with an intuitive graphical interface alongside the command-line workflow.
- **Local execution:** Runs on standard desktop hardware as well as dedicated servers, making it an ideal choice for running translation models locally and offline.

[MTUOC-server on GitHub](https://github.com/mtuoc/MTUOC-server)


##M TUOC-eval

MTUOC-eval is a standalone desktop application for Machine Translation (MT) evaluation and Quality Estimation (QE). It provides an intuitive graphical interface for benchmarking machine translation models and systems using standard rule-based metrics and modern neural models with local GPU acceleration. The tool implements the following metrics:

* Evaluation with references
  * BLEU
  * chrF
  * TER
  * Edit Distance
  * COMET
  * BertScore

* Evaluation without references (quality estimation):
  * COMET
  * SBERT

[MTUOC-eval on GitHub](https://github.com/mtuoc/MTUOC-eval)

MTUOC-eval has a version developed as a web application: [MTUOC-eval-web](https://github.com/mtuoc/MTUOC-eval-web)

---

## TBXTools

A comprehensive tool for automated terminology extraction. TBXTools implements both statistical and linguistic approaches to extract term candidates and automatically detect translation equivalents across parallel and comparable corpora.

[TBXTools on GitHub](https://github.com/grial-research-group/TBXTools)