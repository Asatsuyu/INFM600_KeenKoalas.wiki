- For a particular product (apples), what are the most common pesticides found and how do pesticide concentrations found change over time?
Steps: Create a subset of results data where concentration != NA then run a summary on the subset to find the most common pesticides. Do this for 2014 and 2004 data and compare.

- What kinds of pesticides are found in organic apples and how do they compare to those found in conventional ones?
Steps: Create a subset of Samples data showing only organic samples then create a subset of the results table with detected results that match the primary keys of the organic samples. This gives the data for pesticides detected on organic samples. Run a summary.  

- How do the amounts of pesticides found in a single product vary by state?/What kinds of pesticides are found in different states? (are some more harmful than others?)
Variables: Results$CONCEN, Results$Pestcode, Samples$STATE linked by SAMPLE_PK

- Compare the distribution of pesticides by variety of product (e.g. for apples: Fuji, Granny Smith, Red Delicious, Honeycrisp).
Variables: Results$CONCEN, Results$Pestcode, Samples$VARIETY linked by SAMPLE_PK
Group the results of samples with unknown/NULL variety.
Clean up variety naming.

Graph: Top 10 varieties and pesticides detected