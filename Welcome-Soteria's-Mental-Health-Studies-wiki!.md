Soteria uses [Google Colab](https://colab.research.google.com/) to view and edit notebooks. We currently are only able to use the free tier of Google Colab though, hence we encourage contributers to use [local ipython/jupyther runtimes/kernels](https://research.google.com/colaboratory/local-runtimes.html) to run notebooks that require higher compute/GPUs.

A succinct guide on how to use Google Colab with GitHub can be found [here](https://bebi103a.github.io/lessons/02/git_with_colab.html). The following are additional tips/guidelines:

- When adding notebooks to GitHub, be kind to your fellow *Soteristas* and include a link to Google Colab like [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)]() at the top of the notebook. To do so, please click on the tickbox labeled "Include a link to Colaboratory" as shown in the screenshot below:

![testing](https://github.com/Soteria-Heroes/code-mental-health-studies/blob/main/images/saving-from-collab-to-github-with-colab-button.png)

- Always make sure to select the correct repository, branch and path, as Google Colab does not necessarily sets these when saving notebooks.

- Do not forget to explicitly save to GitHub when you are finished with your work. From Google Colab: `"File" -> "Save a Copy in GitHub"`. This will in effect commit any changes to your notebook to Soteria's git repository, or create a new file if it does not exist.

- Only commit/add Notebooks that are fully functional and that include instructions on how to run the notebook, if that is not self-evident. This includes alerting other Soteristas of high CPU/GPU/memory requirements for running specific notebooks.
