# Testing concrete drivers with pytest
In a concrete driver test, all functions or attributes declared in the concrete driver class itself should be tested. You don't need to worry about testing the inherited functions or attributes since they will be tested elsewhere. 
The python file itself should be named 'test_<file_to_be_tested>.py' (i.e. test_cassini_drivers.py).
Each individual test should be named 'test_<attribute_name>' (i.e. test_instrument_id).

In order to avoid declaring a new driver in each test, drivers should be passed into the tests as fixtures like so:
```
@pytest.fixture
def driver():
    return CassiniIssPds3LabelNaifSpiceDriver("")

def test_instrument_id(driver):
    assert ...
```
Since we are not reading from a label at any point during this test, we can just pass in an empty string into the driver.

### Mocking the spice module
We also have a SimpleSpice class and a get_mockkernels function to avoid having to retrieve information from spice kernels.
The following lines of code will create a mock the spice module to avoid the use of spice kernels.

```
from conftest import SimpleSpice, get_mockkernels

simplespice = SimpleSpice()

data_naif.spice = simplespice
<file_to_be_tested_>.spice = simplespice
label_pds3.spice = simplespice

from ale.drivers.<file_to_be_tested_> import <Driver_to_be_tested>
<Driver_to_be_tested>.metakernel = get_mockkernels
```

### Using propertymock to avoid reading from labels
A concrete driver should be using the various mix-ins to extract the information for its attributes. So instead of having a label that we test on, we can use property mock to change returned values so that we don't have to read from anything during these tests.

For example, the CassiniIssPds3LabelNaifSpiceDriver class has an instrument_id attribute with the following return statement:

`return self.id_lookup[super().instrument_id]`

In order to get a value from the Pds3Label class's instrument_id class without reading it from a label, we create a property mock of instrument_id and change the return value as desired like so:
```
from unittest.mock import PropertyMock, patch

with patch('ale.base.label_pds3.Pds3Label.instrument_id', new_callable=PropertyMock) as mock_instrument_id:
     mock_instrument_id.return_value = 'ISSNA'
```

