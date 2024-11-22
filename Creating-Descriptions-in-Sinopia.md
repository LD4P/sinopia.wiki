## Background
Begin by reviewing the [PCC Sinopia Training modules](https://www.loc.gov/catworkshop/Sinopia-Training/index.html). These modules provide a strong foundation for understanding BIBFRAME linked data and the Sinopia editor. Module 10, [Cataloging Workflow](https://www.loc.gov/catworkshop/Sinopia-Training/Module-10-Cataloging-Workflow.pptx), provides thorough and clear instructions for how to begin BIBFRAME cataloging in Sinopia.  The steps below incorporate PCC Task Group on Metadata Application Profiles templates, which provide a common ground for creating BIBFRAME data according to shared cataloging norms. The following templates may be of interest:

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-b3d3ff9e-7fff-aa6d-dffa-37c936fa2616"><div dir="ltr" style="margin-left:0pt;" align="left">
Template Label | Template ID
-- | --
_PCC BF2 Instance (Monograph) | pcc:bf2:Monograph:Instance
_PCC BF2 Work (Monograph) | pcc:bf2:Monograph:Work
_PCC BF2 Instance (Serial) | pcc:bf2:Serial:Instance
_PCC BF2 Work (Serial) | pcc:bf2:Serial:Work

</div></b>

Examples in this documentation use the Sinopia Stage environment and the Monograph templates. PCC MAPs templates are available in Sinopia Stage and Development environments. 

The scope of these instructions are limited to promoting the use of the Sinopia PCC templates for creating descriptions in the Sinopia editor. For cataloging and metadata creation guidance, please refer to relevant PCC documentation.

## Begin with a BIBFRAME Instance template
Begin cataloging a monograph by starting with the _PCC BF2 Instance (Monograph) template with the template ID pcc:bf2:Monograph:Instance.

Navigate to the _Resource Templates_ tab.

![Screenshot 2024-11-12 at 11 59 21 AM](https://github.com/user-attachments/assets/ffa785b2-ad87-42d7-adae-ac788ba3becf)

Enter the template ID into the search field, and click on the icon to create a new description.

![Screenshot 2024-11-12 at 11 58 19 AM](https://github.com/user-attachments/assets/01dcaf1f-813e-4856-94ba-8c73260b53a1)

Once the template opens, begin creating your description by working down the form and saving as needed. 

![Screenshot 2024-11-12 at 11 57 22 AM](https://github.com/user-attachments/assets/63e3abb4-84d6-489a-9980-499c46ff80d6)

Complete the required fields as desired, with the minimum required fields completed in order to save the resource. and connect it to a new Work.

## After completing the Instance, describe the BIBFRAME Work.
When finished with the Monograph Instance, generate a new work by scrolling to the top of the description and locating the “Instance of” property. Click on the button that says _Create New_ and locate the template for _PCC BF2 Work (Monograph). Be careful to select the correct template as many have a similar name.

![Screenshot 2024-11-18 at 11 38 09 AM](https://github.com/user-attachments/assets/31eba662-9d39-4d7f-9927-12b0fab5d564)

Complete the description and select save. Copy the Work URI. Navigate to the _PCC BF2 Instance (Monograph) template and paste the URI into the “Instance of” property. Save.

The same process can be used with **Serial – Instance** and **Serial – Work templates**.


