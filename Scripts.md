## 01_search_and_display ##

    /** START AND END DATES (SELECT TIME PERIODS THAT YOU WANT THE DATA FOR) **/
    // Dates are specified in the format YYYY-MM-DD
    var ST_DATE = '2017-12-01'; // Start date
    var EN_DATE = '2018-03-01'; // End date
    
    /** CREATE A GEOMETRIC REGION OF INTEREST WITH COORDINATES **/
    //Comment this out for Exercise 1 and draw a polygon
    //Format means [xmin, ymin, xmax, ymax]
    //var geometry = ee.Geometry.Rectangle([-1.60, 10.30, -1.30, 10.60]); //rectangle in Northeastern Ghana
    
    /** LANDSAT PRODUCTS **/
    var IMG_L5 = 'LANDSAT/LT05/C01/T1_SR'; //use for years between 1984 and 2012
    var IMG_L7 = 'LANDSAT/LE07/C01/T1_SR'; //use for years between 1999 and 2021
    var IMG_L8 = 'LANDSAT/LC08/C01/T2_SR'; // use for years between 2014 and 2021
    
    // Select image product, filter by region, filter by date, filter by cloud cover
    var IMG_L5=ee.ImageCollection(IMG_L5)
      .filterBounds(geometry) //Filter image footprints to those that intersect rectangle
      .filterDate(ST_DATE, EN_DATE) // Filter images to dates we require
      .filterMetadata('CLOUD_COVER','less_than',70) // Filter images to ones with less than 70% cloud cover
      .map(function(image){return image.clip(geometry)}) // Clip images to rectangle
      .median() //Take the median image in the data collection
      ;
    print(IMG_L5); // The print statement displays the content of the collection in the console, use this to inspect what is going on
    
    var IMG_L7=ee.ImageCollection(IMG_L7)
      .filterBounds(geometry) //Filter image footprints to those that intersect rectangle
      .filterDate(ST_DATE, EN_DATE) // Filter images to dates we require
      .filterMetadata('CLOUD_COVER','less_than',70) // Filter images to ones with less than 20% cloud cover
      .map(function(image){return image.clip(geometry)}) // Clip images to rectangle
      .median() //Take the median of all pixel values in the image collection
      ;
    print(IMG_L7);
    
    var IMG_L8=ee.ImageCollection(IMG_L8)
      .filterBounds(geometry) //Filter image footprints to those that intersect rectangle
      .filterDate(ST_DATE, EN_DATE) // Filter images to dates we require
      .filterMetadata('CLOUD_COVER','less_than',70) // Filter images to ones with less than 20% cloud cover
      .map(function(image){return image.clip(geometry)}) // Clip images to rectangle
      .median() //Take the median of all pixel values in the image collection
      ;
    print(IMG_L8);
    
    // Set up visualization parameters for showing image in map below
    //parameters for Landsat 5 and 7
    var visParams57 = { 
      bands: ['B4', 'B3', 'B2'],
      min: 100, // Value in the satellite image to translate to darkest pixel in display (0)
      max: 3500, //Value in the satellite image to translate to brightest pixel in display (255)
      gamma: 1.5, //gamma correction factor controls the brightness
    };
    
    //parameters for Landsat 8
    var visParams08 = { 
      bands: ['B5', 'B4', 'B3'],
      min: 0, //Value to map to 0
      max: 3000, //Value to map to 255
      gamma: 1.4, //gamma correction factor controls the brightness
    };
    
    Map.centerObject(geometry, 9); //Center the map at the region of interest
    // Add image for each satellite to the map
    Map.addLayer(IMG_L5,visParams57,'Landsat 5'); 
    Map.addLayer(IMG_L7,visParams57,'Landsat 7');
    Map.addLayer(IMG_L8,visParams08,'Landsat 8');
    
    //Export the image to Google Drive by clicking 'Run' in task bar
    Export.image.toDrive({ 
      image: IMG_L5,
      description: 'landsat5',
      scale: 30,
      region: geometry,
      maxPixels: 1000000000 //default value of maximum pixels
      //if image size is too large, maxPixels may need to be increased
    });
    Export.image.toDrive({ //This will expore the image to Google Drive once run in task bar
      image: IMG_L7,
      description: 'landsat7',
      scale: 30,
      region: geometry,
      maxPixels: 1000000000 //default value of maximum pixels
    });
    Export.image.toDrive({ 
      image: IMG_L8,
      description: 'landsat8',
      scale: 30,
      region: geometry,
      maxPixels: 1000000000 //1000000000 //default value of maximum pixels
    });

## 05_time_series ##
    //input start and end dates of interest
    var ST_DATE = '2015-01-01';
    var END_DATE = '2017-01-01';
    
    // select image collection to use, in this case Landsat 8
    var l8 = ee.ImageCollection('LANDSAT/LC08/C01/T1_SR'); 
    // choose coordinates within Ghana of a region of interest to create a rectangle
    // This polygon will be the boundary around which the image collection is clipped
    var xMin1 = -0.25;
    var yMin1 = 7.45;
    var xMax1 = -0.26;
    var yMax1 = 7.46;
    
    var xMin2 = -1.55;
    var yMin2 = 10.55;
    var xMax2 = -1.56;
    var yMax2 = 10.56;
    
    var xMin3 = -2.25;
    var yMin3 = 6.55;
    var xMax3 = -2.26;
    var yMax3 = 6.56;
    
    //var REG_GH = ee.Geometry.Rectangle([xMin1, yMin1, xMax1, yMax1]);
    //var REG_GH = ee.Geometry.Rectangle([xMin2, yMin2, xMax2, yMax2]);
    var REG_GH = ee.Geometry.Rectangle([xMin3, yMin3, xMax3, yMax3]);
    
    
    //create a function to add an NDVI band to an image collection
    var addNDVI = function(image) {
      var ndvi = image.normalizedDifference(['B5', 'B4']).rename('NDVI');
      return image.addBands(ndvi);
    };
    
    //// Get image collection for Landsat 8, filter by region, filter by date, filter by cloud cover
    var imgCol = ee.ImageCollection(l8
      .filterBounds(REG_GH)
      .filterDate(ST_DATE, END_DATE)
      )
    
    var withNDVI = imgCol.map(addNDVI); //map the NDVI function onto the image collection to add NDVI band
    
    var ndvi = withNDVI.select('NDVI');
    
    // Display the result.
    //var visParams = {bands: ['B4', 'B3', 'B2'], max: 0.3};
    var ndviParams = {min: -1, max: 1, palette: ['blue', 'white', 'green']};
    Map.addLayer(ndvi, ndviParams, 'Greenest pixel composite');
    // Inspect the images selected in the Console to the right
    print("done");
    // Define the chart and print it to the console.
    var chart =
        ui.Chart.image
            .series({
              imageCollection: ndvi,
              region: REG_GH,
              reducer: ee.Reducer.mean(),
              scale: 1000,
              xProperty: 'system:time_start'
            })
            .setSeriesNames(['NDVI'])
            .setOptions({
              title: 'Average Vegetation Index Value by Date for Forest',
              hAxis: {title: 'Date', titleTextStyle: {italic: false, bold: true}},
              vAxis: {
                title: 'Vegetation index (x1e4)',
                titleTextStyle: {italic: false, bold: true}
              },
              lineWidth: 5,
              maxPixels: 1e11,
              colors: ['e37d05', '1d6b99'],
              curveType: 'function'
              
            });
    print(chart);

## 06_indices_images ##
    // select image collection and dates of interest
    var imgColl = 'LANDSAT/LC08/C01/T1_SR';
    var stDate = '2018-01-01';
    var enDate = '2019-01-01';
    
    //select the indices of interest
    //options: 'evi','ndvi','msavi','savi','vari','ndsi','mndwi','ndmi','msi','ndbi'
    var ind1 = 'evi'; //change to first index of interest
    var ind2 = 'ndvi'; //change to second index of interest
    
    
    // Select region of interest
    var REG_CE = geometry;
    
    
    var CLOUDCOV = 50;
    var YEAR = 2019;
    
    /** ############################### DEFAULTS  ############################### **/
    // DATES
    var stSEAS1 = YEAR+0+'-01-01'; // RABI Start
    var enSEAS1 = YEAR+0+'-12-31'; // RABI End
    //var stSEAS2 = YEAR+0+'-06-01'; // KHARIF Start
    //var enSEAS2 = YEAR+0+'-10-30'; // KHARIF End
    
    // IMAGE SOURCES
    var IMG_L5 = 'LANDSAT/LT05/C01/T1_SR'; // FOR 2000 - 2012
    var IMG_L7 = 'LANDSAT/LE07/C01/T1_SR'; // FOR 2000 - 2012
    var IMG_L8 = 'LANDSAT/LC08/C01/T1_SR'; // FOR 2017 - 2019
    var imgColls = [IMG_L5, IMG_L7, IMG_L8];
    
    /** ############################### FUNCTIONS ############################### **/
    
    var getQABits = function(image, start, end, newName) {
    // Compute the bits we need to extract.
    var pattern = 0;
    for (var i = start; i <= end; i++) {
       pattern += Math.pow(2, i);
    }
    // Return a single band image of the extracted QA bits, giving the band
    // a new name.
    return image.select([0], [newName])
                  .bitwiseAnd(pattern)
                  .rightShift(start);
    };
    // Function to mask out cloudy pixels.
    var cloud_shadows = function(image) {
      // Select the QA band.
      var QA = image.select(['pixel_qa']);
      // Get the internal_cloud_algorithm_flag bit.
      return getQABits(QA, 3,3, 'cloud_shadows').eq(0);
      // Return an image masking out cloudy areas.
    };
    // Function to mask out cloudy pixels.
    var clouds = function(image) {
      // Select the QA band.
      var QA = image.select(['pixel_qa']);
      // Get the internal_cloud_algorithm_flag bit.
      return getQABits(QA, 5,5, 'Cloud').eq(0);
      // Return an image masking out cloudy areas.
    };
    // Function to apply masks
    var maskClouds = function(image) {
      var cs = cloud_shadows(image);
      var c = clouds(image);
      image = image.updateMask(cs);
      return image.updateMask(c);
    };
    
    var getLSAT = function(imgColl,REG_CE,stDate,enDate) {
        var IMG_SR=ee.ImageCollection(imgColl)
        .filterDate(stDate, enDate) // Filter images to dates we require
        .filterBounds(REG_CE) //Filter image footprints to those that intersect rectangle
        .map(function(image){return image.clip(REG_CE)}) // Clip images to rectangle
        .filterMetadata('CLOUD_COVER','less_than',CLOUDCOV) // Filter images to ones with less than 20% cloud cover
        .select(['B1','B2','B3','B4','B5','B6','B7','pixel_qa'])
        ;
        var bNames = ['blu','grn','red','nir','sw1','t1','sw2','pixel_qa']; // Default for L5, 7
        if (imgColl == 'LANDSAT/LC08/C01/T1_SR')
        {
          bNames = ['ubl','blu','grn','red','nir','sw1','sw2','pixel_qa']; // Change for L8
        }
        var IMG_RN=IMG_SR.select(['B1','B2','B3','B4','B5','B6','B7','pixel_qa'],bNames);
        return IMG_RN;
    };
    
    /** ############################### IMAGE INDEX FUNCTIONS ############################### **/
    
    var getIndices = function(image)
    {
      var evi = image.expression(
        '2.5 * ((NIR - Red) / (NIR + 6.0 * Red - 7.5 * Blue + 1))', {'NIR': image.select('nir'),'Red': image.select('red'),'Blue': image.select('blu')}
        );
      var ndvi = image.expression(
        '((NIR - Red) / (NIR + Red))', {'NIR': image.select('nir'),'Red': image.select('red')}
        );
      var msavi = image.expression(
      'MSAVI = (1/2)*(2*(NIR+1)-sqrt((2*NIR+1)**2-8*(NIR-Red)))',{'NIR': image.select('nir'),'Red': image.select('red')}
      );
      var savi = image.expression(
      'SAVI = ((NIR - Red) / (NIR + Red + 0.5)) * (1 + 0.5)',{'NIR': image.select('nir'),'Red': image.select('red')}
      );
      var vari = image.expression(
      'VARI = (Green - Red)/ (Green + Red - Blue)',{'Green': image.select('grn'),'Red': image.select('red'),'Blue': image.select('blu')  }
      );
      var ndsi = image.expression(
      'NDSI = (Green - SWIR) / (Green + SWIR)',{
          'Green': image.select('grn'),'SWIR': image.select('sw1')}
      );
      var mndwi = image.expression(
      'NDSI = (Green - SWIR) / (Green + SWIR)',{'Green': image.select('grn'),'SWIR': image.select('sw2')}
      );
      var ndmi = image.expression(
      'NDMI = (NIR - SWIR1)/(NIR + SWIR1)',{'NIR': image.select('nir'),'SWIR1': image.select('sw1')}
      );
      var msi = image.expression(
      'MSI = (NIR - SWIR) / (NIR+ SWIR)',{'NIR': image.select('nir'),'SWIR': image.select('sw1')}
      );
      var ndbi = image.expression(
      'NDBI = (SWIR - NIR) / (SWIR + NIR)',{'NIR': image.select('nir'),'SWIR': image.select('sw1')}
      );
      var indCOLL = ee.ImageCollection.fromImages([evi,ndvi,msavi,savi,vari,ndsi,mndwi,ndmi,msi,ndbi]);
      var bndNames=['evi','ndvi','msavi','savi','vari','ndsi','mndwi','ndmi','msi','ndbi'];
      var outNames=[];
      var b;
      for (b=0;b<bndNames.length;b++)
      {outNames[b]=bndNames[b]}
      var indIMG  = indCOLL.toBands().rename(outNames);
      return(indIMG);
    };
    
    
    var l8 = getLSAT(imgColl,REG_CE,stDate,enDate).mean();
    var indIMG = getIndices(l8);
    print(indIMG)
    
    
    var IMG_1 = indIMG.select(ind1);
    print(IMG_1)
    var IMG_2 = indIMG.select(ind2);
    
    Export.image.toDrive({
      image: IMG_1,
      description: 'Landsat8_'+ind1,
      scale: 30,
      region: geometry
    });
    Export.image.toDrive({
      image: IMG_2,
      description: 'Landsat8_'+ind2,
      scale: 30,
      region: geometry
    });
    

