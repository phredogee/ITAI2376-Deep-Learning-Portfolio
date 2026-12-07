# Course Reflections — Fall 2026

**Student:** Alfredo C. Garza  
**Course:** ITAI 2376 — Deep Learning

## From frameworks to working systems

The course started with foundational questions: which tools help me build neural networks, how different network architectures work, and how a model actually improves during training. By the end of the semester I was applying those ideas in projects that required data processing, evaluation, system integration and user feedback.

## What challenged me

I found that the difficult parts of machine learning often sit between the theory and the running application. For diffusion models I needed to distinguish training loss from how generated samples look. For the intelligent agent I had to separate the language model's plan from the deterministic tools that actually compute a valid lineup.

## What changed in my approach

I became more deliberate about recording results, testing components separately and making limitations visible. In the final agent project, moving from a CLI process to the Ollama REST API made the Streamlit workflow usable; adding explicit database connection closure eliminated resource warnings.

## Most useful lesson

A convincing demo is not the same thing as validated real-world performance. The agent's synthetic tests show that its workflow works, while longer-term accuracy and actual user benefit would require additional data and evaluation.

## Next steps

I'd like to keep improving my understanding of model evaluation, reproducible experiments, and practical AI architectures, while connecting model outputs to applications that people can inspect and control.

*This is a newly prepared portfolio reflection based on the work discussed during the course, not an original graded submission.*
