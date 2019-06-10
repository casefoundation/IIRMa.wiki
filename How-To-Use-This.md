The Impact Investing Relationship Mapper (IIRMa) consists of two main
features:

1.  A relationship-centric display, showing companies and investors
    connected through investment deals. A user can filter the data
    through categories or can click through the display to find more
    detail on the investment deals, including:
    a.  The social, environmental, operational and geographic impact
        sought by the companies and investors
    b.  The total dollar amount raised in each round of investment
    c.  The investors that participated in each individual round of
        investment
    d.  Basic details of the deal structures

The Insights section includes a series of

2.  charts and graphs displaying simple analysis of an aggregated view
    of the data set, for example:
    e.  The prevalence of social, environmental and operational impact
        objectives among investors and entrepreneurs;
    f.  The different geographic focal points of impact; and
    g.  The rate of reporting along each datapoint, among others.

## Bringing Data to Life

Once a users’ dataset has been integrated (link to the direction on API integration & CSV upload), IIRMa will display the ecosystem of relationships between two organizations (here Investors and Companies), and their transactional connections (here investments). Users can customize their search by selecting from various filters. The visualization is designed to centralize filters around one organization type at a time. Users can toggle between these two organizations to center their search around Investor or Company. Users also have the option to see the filtered data in a list view.

## Data Insights

By taking an aggregate view of the data set, the Insights section can be used to demonstrate detailed characteristics, including: breakouts of impact locations, distribution of impact objectives, ranges of investment sizes, frequency of investment rounds and others. 

The examples of Insights we have provided in the code are relatively simple examinations of the data, but given the accuracy and volume of a data set in use, users of the code could apply a more rigorous and complex analysis of their data and update the visualizations to reflect the findings they find most compelling about their data set. 

## Data Taxonomy

The taxonomy included in the Investment Visualization Toolkit is designed in an effort to capture the best, standardized impact investing language currently available. We selected the GIIN Impact Objectives in an effort to use the language developed by the Impact Investing industry’s common association. We also prioritized a framework that easily integrated with the Impact Investing Network Map data partners’ existing infrastructure. 

We believe in standardization of impact language, and are therefore sharing this taxonomy as a starting point for other organizations. We hope together we can continue to build off of in partnership as a part of the Investment Visualization Toolkit.

The terms below indicate the filtering criteria currently available in the Investment Visualization Toolkit open source code:

The taxonomy included in IIRMa is designed to capture the best,
standardized Impact Investing language currently available. We selected
the GIIN Impact Objectives to anchor the language of the Map in the
terms used by the Impact Investing industry's common association. We
also prioritized a framework that easily integrated with the Impact
Investing Network Map data partners' existing infrastructure.

The terms below indicate the filtering criteria currently available in
IIRMa's open source code:

-   -   Objectives: IIRMa incorporates the Social Impact Objectives,
    Environmental Impact Objectives and Operational Impacts, as provided
    by the Global Impact Investing Network's (GIIN) IRIS framework. You
    can find additional details about each impact indicator respectively
    through the GIIN's website: Social Impact Objectives, Environmental
    Impact Objectives and  Operational Impact.

> In order to capture a more robust range of social impact activity
> identified as valuable by experts, you will find the following
> amendments and additions to the Social Impact Objectives:

-   We amended "Equality and empowerment" to include
    "minorities/previously excluded populations"

-   We added "Women and girls" to the Social Impact Objectives list

-   We added "Low income country" to the Social Impact Objectives --
    this qualification is determined by the geographic impact focus of a
    company or investor, and will only be applied for those entries that
    have indicated an impact geography within the countries identified
    by the World Bank as "low income."

-   Industry: To highlight the diverse makeup of social enterprises, we
    have included a "traditional" menu of corporate industry categories.
    IIRMa includes industries consistent with the list used in the GIIRS
    rating system. This industry classification may allow users that are
    less familiar with the language of Impact Investing to more easily
    recognize corporations by their common industry classification. We
    also hoped to demonstrate the breadth of possibility for all
    corporations to advance a social mission.

-   Certifications: We included a filter to highlight ratings and
    certifications of various third-party intermediaries and ratings
    systems. As companies and investors can opt to be evaluated by these
    independent ratings agencies, the certifications allow for a certain
    level of external quality and rigor with regard to a company's or an
    investor's impact commitment, depending on the particular evaluation
    and rating system.

## Transaction-Level Details

A lack of information-sharing around investment and impact performance
data is not a new phenomenon. Across many types of investing, we know
that the culture of sharing is not as robust as we'd like it to be. We
believe sharing of this transaction-level information can begin to
tactically educate new investors with examples of actual impact
investments; therefore, this visualization was built to display certain
details within an investment transaction.

In building the Impact Investing Network Map, our data sources were
publicly sourced and had limitations in detail and accuracy,
particularly at the transaction level. We aimed to be as transparent as
appropriate with historical transaction-level information, while taking
precautions to avoid any misleading or inaccurate portrayals of the
data. Therefore, the code in IIRMa is also structured as follows
regarding transaction level details:

-   For each qualified financing or investment round, it is only
    possible to identify investors that have disclosed their
    participation in that round

-   It is only possible to indicate the overall total fundraising of the
    round, if that information has been made publicly available

-   As the Network Map does not display the individual contribution of
    each disclosed investor within a given fundraising round; the data
    does not attribute any portion of an overall investment round amount
    to any individual or group of investors

As users utilize IIRMa's open sourced assets they may have more detailed
or accurate transaction-level details, making this an area where
customizing the code may be applicable to building more advanced
investment analysis.
