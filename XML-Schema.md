`<ShipsLog>`
  `<LogGUID></LogGUID> **Automatically generated GUID for this individual log file**`
  `<VesselData>`
    `<VesselGUID></VesselGUID> **Generated Randomly at first run**`
    `<VesselName></VesselName> **Name of the Vessel (Eg The Jolly Roger) **`
    `<VesselID></VesselID> **Vessels Registration ID (Eg REG-1234-A)**`
    `<VesselClass></VesselClass> **Vessels Class (Eg Type-A)**`
    `<VesselType></VesselType> **Vessels Type (Eg Merchant)**`
    `<VesselTonnage></VesselTonnage> **Total displacement in dTons of the vessel**`
    `<VesselEndurance></VesselEndurance> **Total amount of time the vessel can operate without resupply**`
    `<VesselJumpRange></VesselJumpRange> **Jump Range of the Vessel**`
    `<VesselTransciever></VesselTransciever> **What Category of Communications equipment does the vessel carry?**`
    `<VesselEmergencyEquipmentCat></VesselEmergencyEquipmentCat> **What Category of Emergency Equipment does the vessel carry**`
    `<VesselColourandMarkings></VesselColourandMarkings> **Colour and Markings of the Vessel (Eg Grey with green ventral stripe)**`
    `<VesselHomePort></VesselHomePort> **Home Starport for the vessel**`
    `<Remarks></Remarks> **Any additional remarks**`
    `<VesselOIC></VesselOIC> **Overall Commander of the vessel**`
  `</VesselData>`
  `<CrewData>`
    `<CrewGUID> **A unique guid for this crewmember**`
      `<CrewName></CrewName> **This crewmembers name**`
      `<CrewAge></CrewAge> **This crewmembers age**`
      `<CrewRank></CrewRank> **This crewmembers rank (if applicable)**`
      `<CrewPosition></CrewPosition> **This crewmembers position aboard the ship**`
      `<CrewHomeworld></CrewHomeworld> **This crewmembers homeworld**`
    `</CrewGUID>`
  `</CrewData>`
  `<CargoData>`
    `<CargoCapacity></CargoCapacity> **Current cargo capacity of the vessel**`
    `<Manifest> `
      `<GeneralCargoItem>`
        `<GUID></GUID> ** GUID for this cargoitem**`
        `<LoadedDate></LoadedDate> **Date the cargo was loaded aboard**`
        `<UnloadedDate></UnloadedDate> **Date the cargo was unloaded from the vessel**`
        `<QuantityinTons></QuantityinTons> **Quantity in tons of the cargo**`
        `<Description></Description> **Description of the cargo**`
        `<PurchasePrice></PurchasePrice> **Self Explanatory**`
        `<PurchaseWorld></PurchaseWorld> **Self Explanatory**`
        `<SalePrice></SalePrice> **Self Explanatory**`
        `<SaleWorld></SaleWorld> **Self Explanatory**`
        `<Hazardous></Hazardous> **Hazardous Cargo Category if applicable**`
      `</GeneralCargoItem>`
      `<Freight>`
        `<GUID></GUID>  ** GUID for this cargoitem**`
        `<LoadedDate></LoadedDate> **Date the cargo was loaded aboard**`
        `<UnloadedDate></UnloadedDate>**Date the cargo was unloaded from the vessel**`
        `<Tons></Tons>  **Quantity in tons of the cargo**`
        `<Fee></Fee> **Fee Payable to the vessel for transporting the freight**`
        `<Value></Value> **Value of the freight**`
        `<Description></Description> **Description of the Freight Contents**`
        `<Hazardous></Hazardous> **Hazardous Cargo Category if applicable**`
        `<Origin></Origin> **Self Explanatory**`
        `<Destination></Destination> **Self Explanatory**`
        `<Customer></Customer> **Self Explanatory**`
      `</Freight>`
    `</Manifest>`
  `</CargoData>`
  `<PassengerData>`
    `<LowBerths></LowBerths> **Number of Usable Low Berths on the vessel**`
    `<MidStaterooms></MidStaterooms> **Number of Usable Staterooms on the vessel**`
    `<HighStaterooms></HighStaterooms> **Number of Usable High Passage Staterooms on the vessel**`
    `<Passengers>`
      `<GUID></GUID>   ** GUID for this passenger**`
      `<Name></Name> **Self Explanatory**`
      `<Age></Age> **Self Explanatory**`
      `<UPP></UPP> **Passengers Universal Personality Profile**`
      `<PassageType></PassageType> **Type of passage the passenger is intending to take**`
      `<Notes></Notes>  **Self Explanatory**`
      `<Origin></Origin> **World at which they boarded**`
      `<Boarded></Boarded> **Date at which they boarded**`
      `<Destination></Destination> **Self Explanatory**`
      `<Deboarded></Deboarded> **Date at which they deboarded**`
      `<Homeworld></Homeworld> **Self Explanatory**`
      `<Occupation></Occupation> **Self Explanatory**`
    `</Passengers> `
  `</PassengerData>`
  `<LogRecords>`
    `<LogEntry>`
      `<EntryDate></EntryDate> **Date at which the log entry was made**`
      `<EntrySequence></EntrySequence> **Incremental log daily entry number**`
      `<ReportingPerson></ReportingPerson> **Name of person making log entry, and position if appropriate**`
      `<Location></Location> **Location at which the log entry was made - Eg. Jewell/Jewell (Spinward Marches 1105)**`
      `<Destination></Destination> **Destination of travel**`
      `<EntryType></EntryType> **Type of Log Entry**`
      `<CaptainsStatus></CaptainsStatus> **Current situation of the Captain/Commanding Officer**`
      `<CrewStatus></CrewStatus> **Current situation of the crew**`
      `<CargoStatus></CargoStatus> **Current situation of the Cargo**`
      `<EntryBody></EntryBody> **Body of the Log Entry**`
    `</LogEntry>`
    `<FlightPlan>`
      `<Sequence></Sequence> **Incremental daily entry number**`
      `<DepartureDate></DepartureDate> **Self Explanatory, eg. 015 1105**`
      `<DepartureLocation></DepartureLocation> **Self Explanatory**`
      `<ArrivalDate></ArrivalDate> **Self Explanatory**`
      `<ArrivalLocation></ArrivalLocation> **Self Explanatory**`
      `<ExpectedTravelTime></ExpectedTravelTime> **Self Explanatory**`
      `<Route></Route> **Self Explanatory**`
      `<PersonsOnBoard></PersonsOnBoard> **Self Explanatory**`
      `<TypeofJourney></TypeofJourney> **Self Explanatory**`
      `<Remarks></Remarks> **Self Explanatory**`
      `<PilotInCommand></PilotInCommand> **Self Explanatory**`
    `</FlightPlan>`
  `</LogRecords>`
`</ShipsLog>`