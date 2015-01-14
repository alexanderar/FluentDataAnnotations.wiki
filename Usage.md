Suppose we have a following ViewModel:

    public class UserViewModel
    {
       public string Name{ get; set; }
       public string Email{ get; set; }
       public string Password{ get; set; }
       public string Phone{ get; set; }
       public int Id{ get; set; }
    }

In order to apply fluent annotations for this model we have to create a class that extends generic `FluentDataAnnotation<T>` class where `T` is our ViewModel:

    public class UserViewModelAnnotations : FluentDataAnnotation<UserViewModel>
    {
        public UserViewModelAnnotations()
        {
            For(m => m.Email)
               .SetReadOnly(true)
                //setting data type for the field (similar to [DataType(DataType.EmailAddress)] attribute)
               .SetDataType(DataType.EmailAddress)
                //setting custom format for the field similar to [DisplayFormat(DataFormatString = "The email is : {0}")]
               .SetDisplayFormat("The email is : {0}")
                //setting display name similar to [Display(Name = "Email")] attribute
               .SetDisplayName("Email")

            For(m => m.Password)
               .SetDisplayName(Account.UserPasswordLabel) //fetching display name from resources
               .SetDataType(System.ComponentModel.DataAnnotations.DataType.Password)


            this.For(m => m.MobilePhoneConfirmationCode).SetDisplayName(Account.LoginVerification_ConfirmationCodeTitle);

            this.For(m => m.Phone)
                 //Phone field will be editable only when current user is in the specific role
                .SetReadOnly(() => !Thread.CurrentPrincipal.IsInRole("AllowEditPhone")) 
                .SetDisplayName(Account.UserPhoneLabel)
                ////Displays the number in the following format original 123456789 => transformed: 123***789
                .ApplyValueTransform(s => Regex.Replace(s, @"(?<=\d{3})\d(?=\d{3})", "*", RegexOptions.Compiled));
        }
    }