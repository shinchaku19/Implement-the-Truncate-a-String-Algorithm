# Implement-the-Truncate-a-String-Algorithm
freeecodecamp

function truncateString(str, num) {
  if (str.length > num) {
    return str.slice(0, num) + "...";
  } else if (str.length <= num) 
  return str.slice(0, num)
 
}
truncateString("A-tisket a-tasket A green and yellow basket", 8);
