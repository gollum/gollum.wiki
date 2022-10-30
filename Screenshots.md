Based on the 5.x release.

1. [General functions](#general)
1. [Emojis](#emojis)
1. [Citations](#citations)
1. [Math](#math)
1. [CriticMarkup Annotations](#criticmarkup)
1. [Right To Left Languages](#right-to-left-languages)
1. [Numbered Headings](#numbered-headings)

![image](https://user-images.githubusercontent.com/7255188/198902777-07441c27-c35a-4dc1-b806-91ffa1908d2a.png)


# General

### Viewing and Editing Pages, GlobalTOC Macro

![](https://user-images.githubusercontent.com/147111/77331201-b1f18d00-6d20-11ea-91ba-733e130f79ae.gif)

### Overview, History, Latest Changes, Compare Views

![Untitled3](https://user-images.githubusercontent.com/147111/77332452-5b854e00-6d22-11ea-8944-a69c9058974f.gif)

# Emojis

## Screenshot

![](https://user-images.githubusercontent.com/29561456/76887098-1f507a00-6858-11ea-812f-b30ac7a3f5a0.png)

# Citations

## Screenshot

![](https://user-images.githubusercontent.com/29561456/76886629-786bde00-6857-11ea-9334-0c4823ca4dd1.png)

## Markup for achieving the above result for citations

```markdown
---
bibliography: zettel.bib
csl: ieee.csl
nocite: |
    
---

# WFDB Record

> **Date:** Tue 10 Mar 2020 06:15:25 AM UTC
> 
> **Summary:** Overview of the Waveform Database (WFDB) record format
>
> **Keywords:** ##summary #wfdb #dataformat #storage #healthcare #opensource #standard 

## **Note Linked To:**

### [The Technology Index](03162020223918-technology-index)
- **Summary:** This index is a compilation of utilities and resources when working with any sort of technology.

---

## **Overview:**

The Waveform Database (WFDB) Library is a record management system to handle already existing databases - it itself is not a database but a collection of tools to handle databases that follow the WFDB format. [@moodyWFDBProgrammerGuide2019] Furthermore, WFDB can be used for viewing, analyzing, and creating recordings of physiological signals [@garciamartinezLoadingPlottingFiltering2017].

## **How It Works:**

The way that the WFDB record format works is that it utilizes [@moodyWFDBProgrammerGuide2019]:

- **Header Files** to specify the characteristics of a signal (sampling frequency, etc.)
- **Annotation Files** to record annotations corresponding to a signal (generally kept in time with the rest of the signal)

## **Example Application - ECG Data:**

For example, when working with ECG data, the format utilizes the header and annotation files as follows [@moodyWFDBProgrammerGuide2019]:

- **Header Files** - could contain information about lead count, calibration format, etc.
- **Annotation Files** - could contain other information such as beat positions.

## **Miscellaneous Notes:**

- WFDB is considered a standard data format within the research world, and has found application in industry as well.
- The WFDB format is generally used for ECG records - however, it can extend to other data formats.
- A possible alternative to the WFDB record format is the European Data Format+ (EDF+) [@garciamartinezLoadingPlottingFiltering2017].

### **References:** 

```

# Math

![Untitled4](https://user-images.githubusercontent.com/147111/77332750-ba4ac780-6d22-11ea-92b3-7bd2c68a2cc2.gif)

# CriticMarkup

![Screen Shot 2020-03-23 at 17 53 01](https://user-images.githubusercontent.com/571173/77343164-8f1ba480-6d31-11ea-891f-b548345f387d.png)

# Right To Left Languages

![RTL](https://user-images.githubusercontent.com/147111/77576265-37b63980-6ed5-11ea-8b77-faf26429c8eb.gif)

# Numbered Headings

See [here](Home#enabling-header-counting).

## Roman

<img width="722" alt="screen shot 2018-10-15 at 01 19 42" src="https://user-images.githubusercontent.com/147111/46923576-d4568580-d019-11e8-9441-257edc3bfe8c.png">

## Tibetan

<img width="696" alt="screen shot 2018-10-15 at 01 19 28" src="https://user-images.githubusercontent.com/147111/46923578-e1737480-d019-11e8-95dc-c28416423082.png">