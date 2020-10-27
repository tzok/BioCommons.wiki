This snippet of code below shows how to parse 3D structural data.

```java
    // will be used later to format deposition date
    final SimpleDateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd", Locale.US);

    // read PDB or mmCIF data from file
    final File file =  new File("1EHZ.pdb");
    final String structureContent = FileUtils.readFileToString(file, StandardCharsets.UTF_8);

    // parse the data
    final PdbParser parser = new PdbParser();
    final List<PdbModel> models = parser.parse(structureContent);

    // focus on the first model only
    final PdbModel firstModel = models.get(0);
    
    // print header information
    System.out.println("PDB id: " + firstModel.idCode());
    System.out.println("Title: " + firstModel.title());
    System.out.println("Classification: " + firstModel.header().classification());
    System.out.println(
        "Deposition date: " + dateFormat.format(firstModel.header().depositionDate()));
    System.out.println(
        "Solved with: "
            + firstModel.experimentalData().experimentalTechniques().get(0).getPdbName());
    System.out.println("Resolution: " + firstModel.resolution().resolution());
    
    // print information about modified residues
    System.out.println("Modified residues:");
    firstModel
        .modifiedResidues()
        .forEach(
            modification ->
                System.out.printf(
                    "  %s.%d %s ~ %s -> %s%n",
                    modification.chainIdentifier(),
                    modification.residueNumber(),
                    modification.residueName(),
                    modification.standardResidueName(),
                    modification.comment()));
```