```
def directory
  {
      latitude: [
        %w(Identification Latitude),
        %w(ILS_Identification Latitude),
        %w(PropertyID Identification Latitude)
      ],
      longitude: [
        %w(Identification Longitude),
        %w(ILS_Identification Longitude),
        %w(PropertyID Identification Longitude)
      ],
      unique_feed_identifiers: [
        %w(id),
        %w(Id),
        %w(Identification IDValue),
        %w(Identification IDType),
        %w(PropertyID Identification PrimaryID),
        %w(Identification PrimaryID),
        %w(Identification SecondaryID),
        %w(Identification IDValue),
      ],
      names:             [
        %w(Identification MarketingName),
        %w(PropertyID Identification MarketingName),
        %w(PropertyID MarketingName),
        %w(Identification MSA_Name),
        %w(Identification MSA_Number),
        %w(Identification OwnerLegalName),
      ],
      urls:              [
        %w(Identification Website),
        %w(Identification WebSite),
        %w(Identification General_ID ID),
        %w(Information DirectionsURL),
        %w(Information FacebookURL),
        %w(Information ListingImageURL),
        %w(Information PropertyAvailabilityURL),
        %w(Information VideoURL),
        %w(PropertyID Identification BozzutoURL),
        %w(PropertyID Identification WebSite),
        %w(PropertyID WebSite),
        %w(Payment CheckPayable),
        %w(Floorplan Amenities General),
      ],
      emails:            [
        %w(PropertyID Address Lead2LeaseEmail),
        %w(PropertyID Address Email),
        %w(Identification Email),
        %w(OnSiteContact Email),
      ],
      phones:            [
        %w(Identification Phone Number),
        %w(Identification Phone Array),
        %w(Identification Fax Number),
        %w(PropertyID Phone PhoneNumber),
        %w(OnSiteContact Phone Number),
      ],
      descriptions:      [
        %w(Information LongDescription),
        %w(Information NeighborhoodText),
        %w(Information OverviewBullet1),
        %w(Information OverviewBullet2),
        %w(Information OverviewBullet3),
        %w(Information OverviewText),
        %w(Information OverviewTextStripped),
        %w(Information ShortDescription),
      ],
      information:       [
        %w(Information YearBuilt),
        %w(Information YearRemodeled),
        %w(Identification TwitterHandle),
        %w(Identification IDValue),
        %w(Information NumberOfAcres),
        %w(Information LeaseLength),
        %w(Information BuildingCount),
        %w(Information UnitCount),
      ],
      address: [
        %w(Identification Address Address1),
        %w(Identification Address ShippingAddress),
        %w(Identification Address MailingAddress),
        %w(PropertyID Address Address),
        %w(PropertyID Address Address1),
      ],
      city:    [
        %w(Identification Address City),
        %w(PropertyID Address City),
      ],
      county:  [
        %w(PropertyID Address CountyName),
      ],
      zip:     [
        %w(Identification Address Zip),
        %w(PropertyID Address Zip),
      ],
      po_box:  [
        %w(Identification Address PO_Box),
      ],
      country: [
        %w(Identification Address Country),
      ],
      state:   [
        %w(Identification Address State),
      ]
  }
end
```