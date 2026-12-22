---
title: Children
summary: Matters involving children have always introduced difficulty in how the child information is optimally stored in Clio. There are currently two separate approaches, neither sufficient on their own to be universal.
authors: [Zayn Ramdass, Claude Opus 5.5]
date: 2026-12-21
---

The existing approaches are the `Minor Child [1..6]` (`Matter.CustomField.MinorChild[1..6]`) contact fields and the various `Child [1..6] - [Name|Age|Initials|Sex|DateOfBirth]` (`Matter.CustomField.Child[1..6][Name|Age|Initials|Sex|DoB]`) open text fields. The former can't store information about any child that's not a minor without being imprecise, while the latter has to tediously store each child's information as a separate attribute. The proposal replaces both with a single set of `Child [1..6]` custom fields, each configured as a contact type. This brings the `Minor Children [1..6]` benefit of accessing the information through contact objects while also supporting the flexibility of the inline property approach.

> Note: For testing purposes, the `Child [1..6]` contact custom fields already exist in Clio.
As of this document's last update, they're all unused across real matters.

## Name

Children are people, and people are most appropriately stored in Clio as contacts. Each contact's name is accessible through the `.Name` merge-tag expansion property.

**Retires:** `Matter.CustomField.Child[1..6]Name`, `Matter.CustomField.MinorChild[1..6].CustomField.Name`
**Changes:** `Matter.CustomField.Child[1..6]Name` or `Matter.CustomField.MinorChild[1..6].CustomField.Name` -> `Matter.CustomField.Child[1..6].Name`

## Sex

Each contact's sex is accessible through the `[Contact].CustomField.Sex` contact custom field.

**Retires:** `Matter.CustomField.Child[1..6]Sex`, `Matter.CustomField.MinorChild[1..6].CustomField.Sex`
**Changes:** `Matter.CustomField.Child[1..6]Sex` or `Matter.CustomField.MinorChild[1..6].CustomField.Sex` -> `Matter.CustomField.Child[1..6].CustomField.Sex`

## Initials

Children are people, and people are most appropriately stored in Clio as contacts. Each contact's initial is accessible through the existing `[Contact].CustomField.Initials` field. Derivation was explored and deemed infeasible for initials, since there are considerations that exceed the capabilities of Microsoft Word field-codes.

**Retires:** `Matter.CustomField.Child[1..6]Initials`, `Matter.CustomField.MinorChild[1..6].CustomField.Initials`
**Changes:** `Matter.CustomField.Child[1..6]Initials` or `Matter.CustomField.MinorChild[1..6].CustomField.Initials` -> `Matter.CustomField.Child[1..6].CustomField.Initials`

## Date of Birth

Each contact's date of birth is accessible through the native `[Contact].DateOfBirth` property and expansions.

**Retires:** `Matter.CustomField.Child[1..6]DoB`, `Matter.CustomField.MinorChild[1..6].DateOfBirth`
**Changes:** `Matter.CustomField.Child[1..6]DoB` or `Matter.CustomField.MinorChild[1..6].DateOfBirth` -> `Matter.CustomField.Child[1..6].DateOfBirth`

> Note: Since all changes are name-only (types remain the same) the relevant expansions aren't enumerated since they remain unchanged.

## Age

Ages are inherently deriveable from an individual's date of birth, so long as the current date is known. Microsoft Word's field-codes provide a layer for this calculation to occur before a generated document is filed or reaches a reviewer. This means that `Age` custom fields on both matters and contacts can be retired, since the proposal pushes all relevant information to be accessed via its contact so derivation remains feasible.

**Retires:** `Matter.CustomField.Child[1..6]Age`, `Matter.CustomField.MinorChild[1..6].CustomField.Age`
**Changes:** `Matter.CustomField.Child[1..6]Age` or `Matter.CustomField.MinorChild[1..6].Age` -> {derived}

## Number of Children

Templates today use a custom field for filling in the number of children relevant to a matter.
The proposal counts the number of children relevant to _the document_ from the total set available on a matter, and adjusts the referential noun accordingly (i.e., "child" vs. "children" always agrees with the number).

**Retires:** `Matter.CustomField.NumberOfChildren`, `Matter.CustomField.Children` (checkbox)
**Changes:** `Matter.CustomField.NumberOfChildren` and `Matter.CustomField.Children` -> {derived, respectively}

## Minor Salience

By design, the proposed `Child [1..6]` fields can include adult children.

Where a template speaks of all the children born to the parties, it includes everyone.
Where it specifically mentions **minor** children, it counts and lists only those under 18.

### Example Cases

1. Matter contains no adult children and one or more children under the age of 18.
   - All children are minors, so the field calculations (i.e., number, listing) are unconditional.
2. Matter contains a single child with no date of birth set.
   - The child is treated as a minor and a `[BIRTHDATE]` placeholder is injected in place of the missing date.
   - The wording about minor children is highlighted to push staff to check the accuracy and amend the language as necessary.
3. Matter contains only adult children, or none.
   - The placeholders remain in place, highlighted, because generating a document involving minor children implies there may be more information not recorded on the matter.
4. Matter contains an adult child and two children under the age of 18.
   - Only the minor children are included in field calculations (i.e., number, listing)
   - The "child" and "children" noun is calibrated by the calculated number.

### Format Awareness

In a table or a list with one child per line, adults are left out without leaving a gap.

Consider a matter like the fourth example case, with two minor children and one adult child:

- C1 = X.Y., born June 6, 2003
- C2 = B.B., born March 4, 2015
- C3 = F.F., born July 9, 2018

Suppose there is a document for this case that needs a sentence in this exact format:

> The parties have two (2) minor children, namely {C2 name}, born {C2 dob}; and {C3 name}, born {C3 dob}.

The current templates seem to both undershoot and overshoot in both existing approaches.

- The number of children is often inconsistently highlighted static text: `two (2)` (likely a sensible default)
- The listing of minor children allocates the proper grammatical form for all six
- The number and listing of children has no awareness of whether the child is a minor

This would result in the following sentence for generated documents with the example data, assuming all information is present on the matter in the expected location for either approach:

> The parties have three (3) minor children, namely X.Y., born June 6, 2003; B.B., born March 4, 2015; F.F., born July 9, 2018; , born ; , born ; and , born .

On top of the primary concern that adult children may be qualified as minors in prose, the inconsistent highlighting raises the margin of error since it may not be a focus of any staff conducting reviews. Furthermore, staff must manually resolve which children are actually relevant to the clause and amend the grammar to work with the number of relevant children.

Given the complexity of the cognition and punctuation, it's argued that the same time could have been spent, or saved, by manually writing it out making the usage of the template inefficient at best and counter-productive at worst.

Using the proposal's calculations, the same sentence in a template would reach reviewers as:

> The parties have two (2) minor children, namely B.B., born March 4, 2015; and F.F., born July 9, 2018.

In contrast, the proposal takes away the sharpest edges; child count calculations are always grounded against the contextualized subset of relevant individuals and the sentence composition is built with salience to only the relevant count.

### Prevalence

The minor-only discussion might initially sound like a niche and, technically, it does only come up in a small set of templates; however, the templates it appears in are used frequently in common matter types.

The aforementioned minor-only language appears in the following templates:

- Judgment of Dissolution of Marriage
- Letter to Guardian ad-Litem regarding Appointment to Case
- Marital Settlement Agreement - with Children, in its Minor Children section
- Motion
- Motion for Finding of Abuse of Allocated Parenting Time
- Parenting Plan, whose table of children also gains a sixth line
- Petition For Temporary and Permanent Relief
- Petition For Temporary and Permanent Relief - Job Search
- Petition for Temporary Allocation of Parenting Time
- Petition for Temporary Child Support and Maintenance
- Petition for Temporary Sole and Exclusive Possession of the Marital Residence
- *Petition for Dissolution of Marriage - with Children

> Templates marked with an asterisk (`*`) include language for both minor-only and all children.

### Verification

The following describes the methodology used to proof and verify the feasibility of the described derivations:

- Test templates with these calculations were generated on the firm's test matter.
- The results were correct both in Clio's PDF and in Word after its fields were updated.
- The minor-children test used sample children typed into the template.
  - This is because the test matter has only an adult child, since the contacts it uses are whitelisted.

These calculations depend on Word updating its fields when a document opens.
See [Calculated Fields](/rules/calculated-fields.md) for more information.
