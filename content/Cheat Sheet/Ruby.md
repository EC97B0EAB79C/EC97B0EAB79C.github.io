---
title: Ruby Cheat Sheet
tags:
  - CheatSheet
---
## Files and Folders

**Work with folders**
```ruby
Dir.pwd
Dir.glob(pattern)
Dir.chdir(dir)
Dir.entries(dir_path)
```

**Work with files**
```ruby
File.directory?(path)
File.file?(path)
File.exist?(file)
File.join(path1, path2)
File.basename(path)
File.size(path)
```

**Write to the end of a file**
```ruby
File.write(path, data, mode: "a+")
```

**Append to a file in real time**
```ruby
file = File.open(logfile, 'a')
file.sync = true
```

**Create, remove, and copy with `FileUtils`**
```ruby
require 'fileutils'

FileUtils.mkdir_p(dir)
FileUtils.rm_r(path)
FileUtils.cp(path1, path2)
```

## HTTP

**Send a GET request**
```ruby
require 'net/http'

response = Net::HTTP.get_response URI url
```

**Send a GET request with parameters and headers**
```ruby
require 'net/http'

def get_request(url, params)
  uri = URI(url)
  uri.query = URI.encode_www_form(params)
  Net::HTTP.start(uri.host, uri.port, use_ssl: uri.scheme == "https") do |http|
    request = Net::HTTP::Get.new(uri, {
      "Accept" => "application/json, text/plain",
    })
    http.request(request)
  end
rescue SocketError => e
  $stderr.puts "Failed to connect: #{e.message}"
rescue Net::OpenTimeout, Net::ReadTimeout => e
  $stderr.puts "Request timed out: #{e.message}"
rescue StandardError => e
  $stderr.puts "HTTP error occurred: #{e.message}"
end
```

**Send a POST request with parameters and headers**
```ruby
require 'json'
require 'net/http'

def post_request(url, params)
  uri = URI(url)
  Net::HTTP.start(uri.host, uri.port, use_ssl: uri.scheme == "https") do |http|
    request = Net::HTTP::Post.new(uri, {
      "Accept" => "application/json, text/plain",
      "Content-Type" => "application/json",
    })
    request.body = params.to_json
    http.request(request)
  end
rescue SocketError => e
  $stderr.puts "Failed to connect: #{e.message}"
rescue Net::OpenTimeout, Net::ReadTimeout => e
  $stderr.puts "Request timed out: #{e.message}"
rescue StandardError => e
  $stderr.puts "HTTP error occurred: #{e.message}"
  nil
end
```

**Send a file with a PUT request**
```ruby
require 'net/http'

uri = URI(url)
file = File.read(path, mode: "rb")
response = Net::HTTP.start(uri.host, uri.port, use_ssl: uri.scheme == "https") do |http|
  request = Net::HTTP::Put.new(uri)
  request.body = file
  http.request(request)
end
```

## Command-Line Options

**Read the options with `OptionParser`**
```ruby
require 'optparse'

options = {}
OptionParser.new do |opts|
  opts.banner = "Usage: example.rb [options]"

  opts.on("-d", "--debug", "Show debug logs") do
    options[:debug] = true
  end

  opts.on("-p", "--preset [PRESET]", "Preset to test") do |preset|
    options[:preset] = preset || "default"
  end

  opts.on("-h", "--help", "Prints this help") do
    puts opts
    exit
  end
end.parse!
```

## Threads

**Create a thread**
```ruby
thread = Thread.new do
  # do sth
end
```

**Wait for a thread**
```ruby
thread.join # suspend until join
thread.join(time_limit) # return nil if not finished in time limit
```

**Kill a thread**
```ruby
thread.kill
```
