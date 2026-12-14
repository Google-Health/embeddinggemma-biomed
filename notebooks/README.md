# EmbeddingGemma for Biomedicine Notebooks

## Quick start and classification

*   [Quick start with Hugging Face](quick_start_with_hugging_face.ipynb) -
    Example of computing embeddings for medical images and text by running the
    model locally from Hugging Face, including task prefixes and smaller
    embedding sizes.

*   [Zero-shot classification](zero_shot_classification.ipynb) - Example of
    classifying medical images without labeled training data by comparing image
    embeddings with text prompts, for single-label and multi-label tasks.

*   [Multi-image classification](multi_image_classification.ipynb) - Example of
    embedding multiple photos of a dermatology case as one input, compared with
    using a single photo and with averaging across separate photo embeddings or
    scores.

## Retrieval

*   [Image, text, and literature retrieval](image_text_and_literature_retrieval.ipynb) -
    Example of retrieving figures and captions from biomedical articles, and of
    retrieving PubMed abstracts that answer biomedical questions with different
    task prefixes.

*   [Clinical guideline retrieval](clinical_guideline_retrieval.ipynb) - Example
    of retrieving sections of clinical practice guidelines for a patient chart
    or a short question, using the clinical query prefixes and document formats.

*   [Electronic health record (EHR) retrieval](ehr_retrieval.ipynb) - Example of
    converting the FHIR resources of a synthetic patient to text and retrieving
    the records that are relevant to a question.

## Linear probing

*   [Linear probe for image classification](linear_probe_image_classification.ipynb) -
    Example of training a linear classifier on frozen image embeddings and
    measuring how many labeled examples it needs.

*   [Linear probe on single-cell gene expression](single_cell_linear_probe.ipynb) -
    Example of filtering single-cell RNA sequencing profiles to the 18,080
    canonical training genes, writing them as text, embedding and visualizing
    them with UMAP, and training a linear classifier for cancer cell lines.

## Fine-tuning

*   [Fine-tune with Hugging Face](fine_tune_with_hugging_face.ipynb) - Example
    of contrastive fine-tuning of the model on image and text pairs using
    Hugging Face libraries.

*   [Fine-tune for image classification](fine_tune_for_image_classification.ipynb) -
    Example of fine-tuning the model with a classification head for multi-label
    image classification using Hugging Face libraries.
