### Vagarant Issues
* Unable to mount /vagrant folder in 1.8.0 for windows. **Solution**: Overall changing windows_unc_path() in C:\HashiCorp\Vagrant\embedded\gems\gems\vagrant-1.8.1\lib\vagrant\util\platform.rb to:

        def windows_unc_path(path)
          path = path.gsub("/", "\\")

          # If the path is just a drive letter, then return that as-is
          return path if path =~ /^[a-zA-Z]:\\?$/

          # Convert to UNC path
          path
        end

### Elastic Issues
* Cannot access localhost:9200 from host machine. **Solution**, pls. do following two settings

        Set port forwording 9200 guest to 9200 host.
        In elasticsearch/config/elasticsearch.yml put network.host: 0.0.0.0

### AnngleJS Issue
* When doing NG-Admin local domain test. Browser has such error "XMLHttpRequest cannot load ??. No
'Access-Control-Allow-Origin' header is present on the requested Resource. Origin 'null' is therefore not allowed access." **Solution**, since the browser is blocking it as it usually allows a request in the same origin for security reasons. The easy way is to just add the [extension](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi?hl=en-US) in google chrome to allow access using CORS. 
        
        Just enable this extension whenever you want allow access to no 'access-control-allow-origin' header request.