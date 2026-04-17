# Library System API - Bug Documentation

This is a buggy Library Management System API built with .NET and n-tier architecture. The system contains **20 intentional bugs** across different layers (Models, Repositories, Services, Controllers, and Configuration).

## Architecture

The application follows n-tier architecture:
- **Models Layer**: Data models (Book, Member, Transaction)
- **Repository Layer**: Data access logic
- **Service Layer**: Business logic
- **Controller Layer**: API endpoints
- **Program.cs**: Dependency injection configuration

---

## Please List all of the bugs you find & where you found it


### EXMPLE **Bug #1: Wrong HTTP Request method in MemberController**
**Location**: `Controllers/MemberController.cs` - Line 38  
**Type**: API Design Error  

**Bug**:
```csharp
    [HttpDelete("{id}")]
    public ActionResult<Member> Update(int id, [FromBody] Member member)
```

=====================================================================
=====================================================================
=====================================================================

### Bug #1 Switched the version from version 10 to version 9
**Location**: BuggyBackend.csproj file Lines 4 & 10
**Type**: 
Bug: 
```csharp
<TargetFramework>net10.0</TargetFramework>
<PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="10.0.0" />
```
Fix:
```csharp 
<TargetFramework>net9.0</TargetFramework>
<PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="9.0.0" />
```

=====================================================================

### Bug #2 Missing a AddAnyOrigin line in our Cors Policy
**Location**: Program.cs file Line 17
**Bug**:
```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowAll", builder =>
    {
        builder.AllowAnyMethod()
               .AllowAnyHeader();
    });
});
```
**Fix**: 
```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowAll", builder =>
    {
        builder.AllowAnyOrigin()
               .AllowAnyMethod()
               .AllowAnyHeader();
    });
});
```

=====================================================================

### Bug #3 Missing line to Use Cors Policy that was made
**Location**: Program.cs file Line 40
Fix: 
```csharp
app.UseCors("AllowAll");
```

=====================================================================

### Bug #4 Missing a closing quote for the email.
**Location**: MemberRepository.cs file line 23
Fix: 
```csharp
new Member { Id = 3, Name = "Ken Martinez", Email = "jmartenezlopez@sjcoe.net", MembershipDate = DateTime.Now.AddMonths(-6)};
```

=====================================================================

### Bug #5 Function has a extra catch that is not needed
**Location**: BooksController.cs line 65
**Bug**:
```csharp
try
            {
                var createdBook = _bookService.AddBook(book);
                return CreatedAtAction(nameof(GetById), new { id = createdBook.Id }, createdBook);
            }
            catch (ArgumentException ex)
            {
                return BadRequest(ex.Message);
            }
            catch (ArgumentNullException ex)
            {
                return BadRequest(ex.Message);
            }
```
**Fix**:
```csharp
try
            {
                var createdBook = _bookService.AddBook(book);
                return CreatedAtAction(nameof(GetById), new { id = createdBook.Id }, createdBook);
            }
            catch (ArgumentException ex)
            {
                return BadRequest(ex.Message);
            }
```

=====================================================================

### Bug #6 Missing scope for IBookRepository in program.cs file
**Location**: Program.cs line 9
**Fix**:
```csharp
    builder.Services.AddSingleton<IBookRepository, BookRepository>();
```

=====================================================================

### Bug #7 Missing extra a extra "=" that will change from assigning to comparing
**Location**: BookRepository.cs Line 37
**Bug**:
```csharp
return _books.FirstOrDefault(b => b.Id = id);
```
**Fix**: 
```csharp
return _books.FirstOrDefault(b => b.Id == id);
```
=====================================================================

### Bug #8 Missing extra "=" that will change from assigning to comparing
Location: MemberRepository.cs Line 40
**Bug**:
```csharp
return _members.FirstOrDefault(m => m.Email = email);
```
**Fix**: 
```csharp
return _members.FirstOrDefault(m => m.Email == email);
```

=====================================================================

### Bug #9 If statement in UpdateMember is only checking for numbers less than 0, not including 0.
**Location**: MemberService.cs Line 69
**Bug**:
```csharp
    if (id < 0)
            {
                throw new ArgumentException("Invalid member ID");
            }
```
**Fix**: 
```csharp
    if (id <= 0)
            {
                throw new ArgumentException("Invalid member ID");
            }
```
=====================================================================

### Bug #10 Missing check so the user is not able to borrow the same book again.
**Location**: LibraryService.cs Line 45
**Fix**:
```csharp
    if (member.BorrowedBookIds.Contains(bookId))
        {
            throw new InvalidOperationException("Member already borrowed this book");
        }
```

=====================================================================

### Bug #11 Add a check so the same book can not be applied to a member.
**Location**: MemberRepository.cs Line 79
**Fix**: 
```csharp
    if (!member.BorrowedBookIds.Contains(bookId))
        {
            member.BorrowedBookIds.Add(bookId);
        }
```

=====================================================================

### Bug #12 Adjust DeleteBook so it doesn't delete a book that has an active transaction open
**Location**: BookService.cs Line 98
**Fix**:
```csharp
var hasActiveTransaction = _transactionRepository
                .GetActiveTransactions()
                .Any(t => t.BookId == id);

    if (hasActiveLoans)
        {
            throw new InvalidOperationException("Cannot delete a book with active loans");
        }
```

=====================================================================

### Bug #13 Add a check to UpdateMember so the user cannot update their email to an email that is tied to another user
**Location**:MemberService.cs Line 85
**Fix**: 
```csharp
    var memberWithSameEmail = _memberRepository.GetByEmail(member.Email);
    if (memberWithSameEmail != null && memberWithSameEmail.Id != id)
        {
            throw new InvalidOperationException("A member with this email already exists");
        }
```

=====================================================================

### Bug #14 No validation check for empty ISBN line
**Location**:BookService.cs Line 57
**Fix**: 
```csharp
    if (string.IsNullOrWhiteSpace(book.ISBN))
        {
            throw new ArgumentException("ISBN is required");
        }
```

=====================================================================

### Bug #15 No validation check for the PublishedYear allowing any year
**Location**: BookService.cs Line 62
**Fix**: 
```csharp
if (book.PublishedYear <= 0 || book.PublishedYear > DateTime.Now.Year)
{
    throw new ArgumentException("Published year is invalid");
}
```

=====================================================================

### Bug #16 No validation for AvailableCopies
**Location**:BookService.cs Line 67
**Fix**: 
```csharp
if (book.AvailableCopies < 0)
    {
        throw new ArgumentException("Available copies cannot be negative");
    }
```

=====================================================================

### Bug #17 Missing valid email validation to check for valid email format
**Location**: MemberService.cs Line 52   MAYBE NOT A BUG
**Fix**: 
```csharp
if (!new System.ComponentModel.DataAnnotations.EmailAddressAttribute().IsValid(member.Email))
{
    throw new ArgumentException("Member email is invalid");
}
```

=====================================================================

### Bug #18 No validation for name when updating a member, allowing for empty strings
**Location**: MemberService.cs Line 90
**Fix**: 
```csharp
if (string.IsNullOrWhiteSpace(member.Name))
{
    throw new ArgumentException("Member name is required");
}
```

=====================================================================

### Bug #19 No validation for email when updating a member, allowing for empty/invalid strings
**Location**: MemberService.cs Line 94
**Fix**: 
```csharp
if (string.IsNullOrWhiteSpace(member.Email))
{
    throw new ArgumentException("Member email is required");
}

if (!new System.ComponentModel.DataAnnotations.EmailAddressAttribute().IsValid(member.Email))
{
    throw new ArgumentException("Member email is invalid");
}
```

=====================================================================

### Bug #20 return a CreatedAtAction instead for a 201 status code
**Location**: LibraryController.cs Line 24
**Fix**: 
```csharp
return CreatedAtAction(
    nameof(GetMemberTransactions),
    new { memberId = transaction.MemberId },
    transaction
);
```

=====================================================================

### Bug #21 Change http method from POST to PUT.
**Location**: LibraryController.cs Line 40
**Bug**: 
```csharp
[HttpPOST("return/{transactionId}")]
```
**Fix**: 
```csharp
[HttpPut("return/{transactionId}")]
```
=====================================================================
=====================================================================
=====================================================================