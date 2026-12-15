Below is how you will encode data needed to be included in the PCD Action Center website:

    1. PROJECTS

        Project Cover Page
            - search for the "PROJECT'S COVER PAGE", then below is the hardcoded data
            - EXAMPLE:
                {
                    name: "NEW LUCENA GOVERNMENT CENTER",
                    url: "https://lh3.googleusercontent.com/d/1tOmgkkK3H2bB5ZbxbkS41h1_0y_YhDYv=w1000",
                    driveUrl: "https://drive.google.com/file/d/1tOmgkkK3H2bB5ZbxbkS41h1_0y_YhDYv/view",
                }
            - copy & paste the example above into the right line(base on alphabetical order) and edit only the unique ID of the photo from gdrive.
                example:
                    "1tOmgkkK3H2bB5ZbxbkS41h1_0y_YhDYv" in both the "url" and "driveUrl" variable and save the file.
        
        Project Contents Page
            - search for the "CONTENT OF THE PROJECTS", then below is the hardcoded data
            - EXAMPLE:
                {
                    name: "New Lucena OPTION 2_page-0001.jpg",
                    url: "https://drive.google.com/thumbnail?id=1NFJc4EG5xy2bPK2W3BZQdW5koKtS7MVk&sz=w1000",
                }
            - copy & paste the example above into the right line(base on alphabetical order) and edit only the unique ID of the photo from gdrive.
                example:
                    "1NFJc4EG5xy2bPK2W3BZQdW5koKtS7MVk" in the "url" variable and save the file.
        
        Project Gallery Layout
            - search for the "PROJECT'S GALLERY LAYOUTING", then below is the hardcoded arrangements of the gallery grid
            - add your new project property in the right line on the calls like in the example below
            - EXAMPLE:
                "UNGKA-AGANAN FLYOVER": ungkaAgananFlyoverImages,
                "WATER STORAGE": waterStorageImages,
                "X-RAY & CT-SCAN": xRayAndCTScanImages,
            - where "WATER STORAGE" is the value of the variable "name" you will see in the PROJECT COVER PAGE, and
            - "waterStorageImages" is the const variable that you will see in the PROJECT CONTENT PAGE; and ":" is just a seperator


    2. PROGRAMS

        Program Cover Page
            - search for the "ENCODING OF CONTENT FOR PROGRAMS", then below is the hardcoded data
            - EXAMPLE:
                {
                    name: "PEOPLE CENTERED GOVERNANCE",
                    driveUrl: "https://drive.google.com/file/d/1muhjhGW5HcM6dEkRmylhvhZ3DXWKTmTS/view?usp=drive_link",
                    imageUrl: "https://drive.google.com/thumbnail?id=1muhjhGW5HcM6dEkRmylhvhZ3DXWKTmTS&sz=w1000",
                },
            - copy & paste the example above into the right line and edit only the unique ID of the photo from gdrive.
                example:
                    "1muhjhGW5HcM6dEkRmylhvhZ3DXWKTmTS" in both the "driveUrl" and "imageUrl" variable and save the file.

        Programs Content Page
             - search for the "PROGRAM'S COVER PAGE", then below is the hardcoded data
             - EXAMPLE:
                {
                    name: "PEOPLE CENTERED GOVERNANCE",
                    driveUrl: "https://drive.google.com/file/d/1muhjhGW5HcM6dEkRmylhvhZ3DXWKTmTS/view?usp=drive_link",
                    imageUrl: "https://drive.google.com/thumbnail?id=1muhjhGW5HcM6dEkRmylhvhZ3DXWKTmTS&sz=w1000",
                }
            - copy & paste the example above into the right line and edit only the unique ID of the photo from gdrive.
                example:
                    "1muhjhGW5HcM6dEkRmylhvhZ3DXWKTmTS" in the both "driveUrl" and "imageUrl" variable and save the file.

        There's no grid layouting in the Programs because it will based its order to the encoding in "PROGRAM'S COVER PAGES" which is also true in its "CONTENTS".

    
    3. Executive Orders
        - search for the "ENCODING OF EOs"
            - hardcoding is designed as a list of array which are ["quickview", "2020", "2021", "2022", "2023", "2024", "2025", "2026"]
        - EXAMPLE:

            - quickview
                {
                ref: "E.O. 010 S. 2026",
                desc: "Turista sa Kabanwahanan",
                link: "https://drive.google.com/file/d/1hAWGT2hNW64umBp7vMg6Kb8Wdu7pJX3P/view?usp=drive_link",
                image: "https://drive.google.com/thumbnail?id=13kIl_USY_xiRDznYiuJvxD9eahbUA2kA&sz=w1000"}
                
                - where the "link" variable is the link(gdrive) from the pdf file(edit the drive unique ID only.)
                - where the "image" variable is the link(gdrive) from the photo of cover page converted from PDF into PNG.

            - 2020
                {
                    ref: "EXECUTIVE ORDER NO. 300, SERIES OF 2020",
                    desc: "An Order Implementing The “Limpyo Dalanon” In The Province Of Iloilo",
                    link: "https://drive.google.com/file/d/17K3Ql2_W4-MXEvqyvHbxcqfUtSVtDl8M/view"
                }

                - where the "17K3Ql2_W4-MXEvqyvHbxcqfUtSVtDl8M" is the unique ID of the pdf file from gdrive.


    5. VIDEOS
        - search for the "ENCODING OF VIDEOS", then below is the hardcoded data
        - EXAMPLE:
            {
                Category: "PROJECT VIDEOS",
                Title: "UPDATED AVP FOR GOVS PROJECT",
                Embed:
                '<iframe width="560" height="315" src="https://www.youtube.com/embed/TDsiSLc73m8?si=YwRL8FomNWkSxLUl" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>',
            }
        
        - where the value of "Embed" will be seen on the "YOUTUBE" SHARE > EMBED button, then copy the "<IFRAME>" code and paste it between the ' & '.
        - where the value of "Embed" will be seen on the "FACEBOOK" MORE > EMBED button, then copy the "<IFRAME>" code and paste it between the ' & '.

    6. MAPS
        - search for the "ENCODING OF DATA FOR MAPS", then below is the hardcoded data
        - EXAMPLE:
            {
              name: "POWER GENERATION, DISTRIBUTION, AND FRANCHISE AREAS",
              link: "https://drive.google.com/thumbnail?id=1Sxkv2cwhwRaXpTfnMQB5KYTyGnhydjOi&sz=w1000",
            }
        - where the "1Sxkv2cwhwRaXpTfnMQB5KYTyGnhydjOi" is the unique ID from the gdrive link.

    7. Homepage Graphicals
        - search for the "Graphicals, defined for homepage are stored"
        - EXAMPLE:
            const homeData = {
                leftFbIframe: "https://www.facebook.com/PCDACIloilo",
                rightFbIframe: "https://www.facebook.com/balita.kapitolyo",
                communityDefenseImg: "https://lh3.googleusercontent.com/d/  1yddSy7DbwLg65chHJxaUTOvmexd7Zz1g=w1000",
                pressConferenceImg: "https://lh3.googleusercontent.com/d/1K-nXTHjtfRmK5wVfHJqUJOr4JRCjfk-x=w1000",
                chiefOfOfficesImg: "https://lh3.googleusercontent.com/d/16ztWvxLEstc3pWoqHCO-91aDi6WdL2o7=w1000",
                orgChartImg: "https://drive.google.com/thumbnail?id=1YXbfb_UnrAZh7Oks7iDO7_pN25y0C6P8&sz=w1000"
            };
    
    8. IPG Offices
        - search for the "hardcodedOffices"
        - EXAMPLE:
            {
                name: "Association of Iloilo Provincial Government Employees",
                imageUrl: "https://drive.google.com/thumbnail?id=1ZZSSWblgSeH_3KZUJTspioJIUDP6jMWc&sz=w1000",
                driveUrl: "https://drive.google.com/file/d/1ZZSSWblgSeH_3KZUJTspioJIUDP6jMWc/view",
            }
        - where the "imageUrl" is the image preview that on the IPG Offices tab.
        - where the "driveUrl" is the file that will be opened after the link is clicked.

VIEW THE CHANGES IN THE "LIVE VIEW" for TESTING BEFORE COMMITTING THE CHANGES INTO THE REPOSITORY WHERE IT HAS A AUTO-REDEPLOYING INSTANCE TO AVOID THE CRUMBLING OF THE WEBSITE.