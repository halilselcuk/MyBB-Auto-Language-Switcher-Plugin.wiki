Plugin checks your global.php to whether function caller is exist or not exist. If caller not found you will see this warning message. 

The function is used to switch users language. If the function is not called, the plugin will not work.

# Fix
Function must be called. There are two ways.
### Plugin's Adder
You can find this feature on warning. 

### Add Yourself
Add this code:

`if(function_exists('otodil')) otodil();`

Under this code:

`$mybb->post_code = generate_post_check();`