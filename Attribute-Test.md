```C#
        [TestMethod]
        public void Test_Int_Range_0_To_1()
        {
            var attribute = new RangeAttribute(0, 1) { ErrorMessage = "0: {0}, 1: {1}, 2: {2}" };

            int model = 2;
            var isValid = attribute.IsValid(model);
            var result = attribute.GetValidationResult(model, new ValidationContext(model));
            
        }
```