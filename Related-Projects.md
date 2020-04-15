On this page:
1. [Dublin Core AP](#dublin-core-application-profile-dcap)
1. [RDF AP Requirements](#rdf-ap-requirements)
1. [BIBFRAME](#bibframe)
1. [RDA profiles](#resource-description-and-access-rda)
1. [ContentDM](#contentdm)
1. [Digital Public Library of America (DPLA)](#digital-public-library-of-america-dpla)
1. [YAMA](#yama)
1. [W3C DCAT Profiles](#w3c-dcat-profiles)
1. [CEDAR Metadata](cedar-metadata)
1. [Readings](#readings)

# Dublin Core Application Profile (DCAP)

Dublin Core Application Profiles were based on the [Dublin Core Abstract Model](http://www.dublincore.org/specifications/dublin-core/abstract-model/) and the [Singapore Framework](http://dublincore.org/documents/singapore-framework/).

The general model of application profiles was described in the Singapore framework. This modeled the building blocks of a profile with an aim to maximize reusability. 

![](https://github.com/dcmi/dcap/blob/master/prior_art/singapore-framework.png)

One implementation step was the creation of a constraint languaged, the [Description Set Profile (DSP)](http://www.dublincore.org/specifications/dublin-core/dc-dsp/), that contained the detailed, and potentially machine-actionable, description of the "things" the profile would describe and the terms used to describe them.

![](http://www.dublincore.org/specifications/dublin-core/dc-dsp/2008-03-31/dsp-uml.png)

# RDF AP Requirements

A Dublin Core project developed [RDF AP Requirements](https://github.com/dcmi/repository/blob/master/wikis_pre2016/architecture/mediawiki/RDF_Application_Profiles/Requirements.md) for an application profile with an emphasis on RDF as the base model. There are specific lists for requirements for classes, properties and values, as well as some general requirements.

#  BIBFRAME

The BIBFRAME project has developed two online profile editors. These allow you to modify existing profiles or to create a profile "from scratch." To some extent they favor the creation of profiles of the BIBFRAME vocabulary, but might be usable for other profiles as well.

## LoC Profile editor
  1. [Create new profile](http://bibframe.org/profile-edit/#/profile/create)
  1. [Profile list](http://bibframe.org/profile-edit/#/profile/list)

## Stanford Profile editor (synopia)
1. [Sinopia home page](https://sinopia.io/)
2. [Sinopia profile editor](https://profile-editor.sinopia.io/#/profile/sinopia)

# Resource Description and Access (RDA)

1. [Report of the RDA Application Profiles Working Group](http://www.rda-rsc.org/sites/all/files/Interim%20Report%20of%20the%20RDA%20Working%20Group%20on%20Application%20Profiles.pdf)
1. [EURIG Application Profile (PDF)](https://d-nb.info/1186104252/34)

# ContentDM

[ContentDM](https://www.oclc.org/en/contentdm.html) is an OCLC metadata creation product that uses a single-resource model. This means that there are no separate entities, just a single entity that is described by the metadata. It primarily uses Dublin Core terms. Here are some links to documentation for some projects using ContentDM:

1. [University of Washington](https://www.lib.washington.edu/cams/mig/advice)
1. [Utah State University](https://digitalcommons.usu.edu/cgi/viewcontent.cgi?article=1285&context=lib_pubs)
1. [Hamilton Library - comparing ContentDM, DC Terms, MARC](https://elib.hamilton.edu/mapping-contentdm-metadata-dublin-core)
1. [Webjunction - best practices for sharing](https://www.webjunction.org/content/dam/WebJunction/Documents/webjunction/BPG19.pdf)

# Digital Public Library of America (DPLA)
[Metadata Application Profile - PDF](https://pro.dp.la/hubs/metadata-application-profile)

# YAMA
"Yet Another Metadata Application Profile" ([YAMA](https://nishad.github.io/yama/spec/latest/)) is a YAML-based "preprocessor to create standard metadata application profile formats". It relies on versioning to allow appropriate processing of profiles and validation of profiles. It makes use of concepts introduced in the Dublin Core Application Profiles: descriptions and statements. 

# W3C DCAT Profiles

1. [Round up of definitions of profiles](https://www.w3.org/2017/dxwg/wiki/ProfileContext)
1. [DCAT profile "part" description vocabulary](https://w3c.github.io/dxwg/profilesont/)

# CEDAR Metadata

"Our approach centers on the use of metadata templates, which define the data elements needed to describe particular types of biomedical experiments. The templates include controlled terms and synonyms for specific data elements.  CEDAR uses a library of such templates to help scientists submit annotated datasets to appropriate online data repositories."

The Workbench has an interface for the creation of metadata. While not specifically about profiles, this could be used for the creation of profiles. What we are calling entities or descriptions they call "elements" and statements are "fields".

1. [CEDAR Workbench](https://metadatacenter.org/)

# Readings

1. [Warwick Framework](http://dlib.org/dlib/july96/lagoze/07lagoze.html), 1996