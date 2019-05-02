### A simple function to calculate the sum down to 1.
```python
function A(a)
{
	if(a==1)
		return 1;
	return a+A(a-1);
}
```