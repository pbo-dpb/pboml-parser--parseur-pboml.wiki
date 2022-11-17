Welcome to the PBOML wiki! This wiki is used to describe the PBOML language, a human-readable data serialization language based on YAML and used to publish analysis products on the PBO website.

***
🌐  English • [Français](./FR:-Accueil)
***

## Why PBOML?

PBOML is used to publish certain types of reports and analyses produced by the Office of the Parliamentary Budget Officer. Although its design was strongly oriented by this rather specific use, the imperative to keep the language and related tools content agnostic is a guiding value in their development.

The PBOML language was designed to meet simple but crucial requirements in the context of an organization producing a large quantity of specialized publications under high constraints.

### Target Users

The use of PBOML in publishing operations must be possible for a continuum of three levels of users

- _Administrative staff_: with a one-hour training, with no prior programming experience, to make minor changes (e.g., fixing a typo) via a graphical interface or, very occasionally, directly in a document's source code.
- _Economic/Financial Analysts_: one hour training and prior experience with command line statistical analysis tools and/or script programming (Stata, MATLAB, R, etc.). These users should be able to assist the developer during the publishing process (by manually modifying numbers or text contained in a pre-structured PBOML document).
- _Junior Developer_: advanced training, able to manipulate an entire document based on the documentation and involving analysts in the review/publishing process.

PBOML stands in contrast to other alternative formats that are more difficult to operate without extensive training, such as LaTeX.
