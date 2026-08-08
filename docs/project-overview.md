# Project Overview: Legislation Summarization

## Project Summary

The **Legislation Summarization** project aims to develop a domain-specific Natural Language Processing (NLP) solution that automatically generates concise, accurate, and legally faithful summaries of legislative documents such as bills, statutes, and proposed legislation. The solution leverages a transformer-based sequence-to-sequence model (**Hugging Face BART**) fine-tuned on the **FiscalNote BillSum** dataset to produce high-quality abstractive summaries while preserving the legal intent and key provisions of the original legislation.

The project demonstrates the complete machine learning lifecycle, from dataset preparation and model fine-tuning to evaluation and production deployment using **Amazon SageMaker Inference Pipelines**.

---

## Business Problem

Legislative documents are typically lengthy, complex, and written in formal legal language, making them difficult to review efficiently. Legal professionals, policymakers, researchers, journalists, and citizens often need to understand the key objectives and policy changes within a bill without reading hundreds of pages of legal text. Manual summarization is time-consuming and requires significant domain expertise. An automated legislation summarization solution can improve productivity, increase accessibility, and enable faster analysis of legislative documents.

---

## Objectives

* Develop a transformer-based model for abstractive legislation summarization.
* Fine-tune the Hugging Face BART model using the **FiscalNote BillSum** dataset.
* Generate concise, coherent, and legally accurate summaries.
* Evaluate model performance using standard summarization metrics.
* Deploy the trained model as a scalable inference endpoint using Amazon SageMaker.
* Demonstrate an end-to-end production-ready NLP and MLOps workflow.

---

## High-Level Solution

The solution ingests legislative bill text, preprocesses the documents, and generates summaries using a fine-tuned BART model. The trained model is packaged and deployed on Amazon SageMaker as a scalable inference service, enabling applications to generate summaries through REST APIs.

---

## Dataset

**Dataset:** FiscalNote BillSum

**Source:** https://huggingface.co/datasets/FiscalNote/billsum

**Description:**
BillSum is a benchmark dataset for legislative summarization containing U.S. Congressional and California legislative bills paired with expert-written summaries. It is widely used for evaluating transformer-based summarization models in the legal domain.

---

## Technology Stack

* **Programming Language:** Python
* **Deep Learning Framework:** PyTorch
* **NLP Framework:** Hugging Face Transformers
* **Model:** BART (facebook/bart-large-cnn)
* **Dataset:** FiscalNote BillSum
* **Cloud Platform:** Amazon SageMaker, Amazon S3
* **Deployment:** Docker, SageMaker Inference Pipelines
* **API Framework:** FastAPI

---

## Expected Deliverables

* Fine-tuned BART legislation summarization model
* Data preprocessing and training pipeline
* Model evaluation report
* SageMaker deployment artifacts
* REST API for legislation summarization
* End-to-end project documentation
* Demonstration application

---

## Key Learning Outcomes

* Domain-specific transformer fine-tuning
* Automatic Text Summarization (ATS)
* Working with long-form legal documents
* Sequence-to-sequence model evaluation
* Production deployment using Amazon SageMaker
* Building an end-to-end MLOps pipeline for NLP applications
