# About

The data privacy compliance rule set encodes data privacy and protection laws from around the world and returns risk and compliance assessments regarding the proposed use of a person's personal data.

Who would want to use this? Anyone considering processing, publishing, storing, deleting, or transferring someone else's personal data or personally identifiable information (PII). Likewise, anyone wanting to see what can legally be done with their personal information.

There are numerous laws around the world that govern what can and can't be done with someone's personal data. In the European Union, there's the Data Protection Directive and the proposed General Data Protection Regulation, as well as numerous other treaties, regulations, and court opinions governing personal data. In the U.S., there are dozens of federal regulations pertaining to personal data, such as the Health Information Portability and Accountability Act, the Online Privacy Protection Act, and the Electronic Communications Privacy Act. Additionally, many U.S. states have their own laws, and common law principles such as tort and libel apply. In Australia, there's the Australian Federal Privacy Act. In Canada, the Personal Information Protection and Electronic Documents Act. The UK has the Data Protection Act of 1998. France, Switzerland, India, Nigeria, and Pakistan all have laws that apply to personal data. And that's just scratching the surface.

Since information can go global in milliseconds, it's critical that people responsible for handling and processing personal data ensure that they're in compliance with this transnational body of legal rules.

The rules in this module take, as input, information about a proposed use of personal data. they then determine which laws apply to that situation and, of those that apply, which are at risk of being violated. The result is a probabilistic risk assessment that flags transactions that are likely to be out of compliance.

# Project Scope

We'd like to include rules from all data protection regimes around the world. That way, no matter where the data subject and data controller are, this rule set will be able to give a comprehensive risk assessment.

So the project scope is:

1. All laws pertaining to the use of personal data,
1. In all jurisdictions around the world, and
1. Keeping the rules updated as regulations change.

## Applicable Regulations

There are hundreds of data privacy and protection laws around the world, and it's not feasible to list them all here. Some of the more important ones are:

- General Data Protection Regulation (EU)
- Health Information Portability and Accountability Act (U.S.)
- Online Privacy Protection Act (U.S.)
- Electronic Communications Privacy Act (U.S.)
- Federal Privacy Act (Australia)
- Personal Information Protection and Electronic Documents Act (Canada)
- Data Protection Act of 1998 (UK).
- Data projection laws from China, France, Switzerland, India, Nigeria, and Pakistan.
- Children’s Online Privacy Protection Act (U.S.), 16 C.F.R. Part 312
- [Video Privacy Protection Act of 1988](https://github.com/foundation-for-computable-law/hammurabi/blob/master/hammurabi/us/fed/reg/privacy/vppa.py) (U.S.), 18 U.S.C. 2710
- California "Shine the Light" Law (U.S.), Cal. Civil Code. § 1798.83

## Topics to Model

Specific questions that the system should answer:

1. Can the data be collected?
1. Can the data be processed?
1. Can the data be transmitted/transferred?
1. Can the data be published?
1. Can the data be stored?
1. Can/must the data be deleted? When?
1. Must the data be anonymized or pseudonymized?
1. Might there be a fundamental rights conflict?
1. Is advance notice to the data subject required?
1. Must the data subject be given any control over their information?
1. Use of data by government agencies (non-law enforcement)
1. Reporting of data breaches

# Rule Modeling

## Sample Rules

An model of the Video Privacy Protection Act of 1988 [can be found here](https://github.com/foundation-for-computable-law/hammurabi/blob/master/hammurabi/us/fed/reg/privacy/vppa.py).

## Data Model

The input facts to be consumed by this rule set [can be found here](https://github.com/foundation-for-computable-law/hammurabi/blob/master/hammurabi/shared/dataprivacy.py).

# Using

## High-Level Rule

## API

## Uncertainty Quantification

# Partners


