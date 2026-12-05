# API Interaction Summary

## 1. What is a REST API?

A REST API allows two applications to communicate with each other over the internet using HTTP methods. It helps users request and exchange data in formats such as JSON.

## 2. HTTP Status Codes Observed

- **200 OK:** The request was successful and the server returned the requested data.
- **404 Not Found:** The requested resource could not be found on the server.

## 3. jq Filter Used

```jq
{name: .name, repos: .public_repos, followers: .followers, joined: .created_at}

cat >> API/api_summary.md <<'EOF'
cat > API/api_summary.md <<'EOF'
# API Interaction Summary

## What is a REST API?
A REST API allows applications to communicate over HTTP. It helps applications request and exchange data, commonly in JSON format.

## HTTP Status Codes
- 200 OK: The request was successful.
- 404 Not Found: The requested resource could not be found.

## jq Filter Used
`{name: .name, repos: .public_repos, followers: .followers, joined: .created_at}`

- `.name`: GitHub user's name.
- `.public_repos`: Number of public repositories.
- `.followers`: Number of followers.
- `.created_at`: Account creation date.
- `jq`: Extracts and formats JSON data.

## API Sources
- https://api.github.com/users/mayankbarnwal3
- https://jsonplaceholder.typicode.com/posts

## Result
Both API responses were fetched and saved as JSON files inside the API folder.
