**Q. How can I change the login URL?**  

A. *org.tanujb.gateway.config.spring.SecurityConfig* has **LOG_IN_URL** static variable, change its value to the URL which you want for authentication.

**Q. How can I add a resource which is not secured (should not be authenticated)?**  

A. Add URL pattern in *org.tanujb.gateway.config.spring.SecurityConfig.configure()*. Assume we want *'/unauthorized'* to be available without authentication, then add the URL in following manner:

    .antMatchers(HttpMethod.GET, "/unauthorized").permitAll()

**Q. How can I add URL patterns restricted to specific role (authorizes to specific roles)?**  

A. Add URL pattern in *org.tanujb.gateway.config.spring.SecurityConfig.configure()*. Assume we want *'/admin'* to be available only to ADMIN users, then add the URL in following manner:


    .antMatchers(HttpMethod.GET, "/admin").hasRole("ADMIN")