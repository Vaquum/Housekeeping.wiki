# Technology Stack

## Motivation

An essential amount of productivity potential can sink into learning curves, adapting to namespaces and opinionated workflows, dealing with depencies and versions, and so forth. This is not where we want to invest our time, and therefore it is practically very valuable to lock-in with a set of technologies that cover our needs, and then become highly specialized in working with those.

## Choosing Technologies

How do you choose the technologies you work with day-to-day? First, we have two categories to consider here: 

* Standard Technology
* Optional Technology

**Standard Technology** covers the technologies that form the base of our technology stack. These are not optional, but everyone working in Vaquum uses these technologies for their coverage area. 

**Optional Technology** covers the technologies that we may use from time to time. These are optional, and everyone is free to choose the technologies they use, as long as the same job would not be doable similarly with one of the **Standard Technologies**. 

NOTE: Technologies should never be used or adopted "on a whim", but must be discussed mutually before adding them to the list of **Optional Technologies**. Once on that list, one can use those technologies as needed. But the emphasis should always be on using the **Standard Technologies**.

## Standard Technologies

* `Python 3.12` as the base for all programming tasks
* `Conda` for virtual environments
* `python-dotenv` for reading local environment variables
* `tf.keras` as inference engine
* `Talos` for all iterative inference experimentation
* `scikit-learn` for various machine learning and data analysis tools
* `Pandas` for the great majority of various data science workflows
* `Numpy` for all other fundamental numerical computations
* `TinyDB` for document-oriented data management
* `CSV` files for tabular data management
* `TA` for technical analysis indicators

NOTE: Data visualization should always be done using the `plot()` method available in Pandas `DataFrame` and `Series` objects.

## Optional Technologies

* `pymc` for probabilistic programming
* `statsmodels` for classic statistical modelling
* `arch` for financial econometric modelling
* `pennylane` for quantum statistics
* `psql` for relational data management
* `Jupyter Notebook` for a notebook-based development environment
* `FastAPI` for REST API building
