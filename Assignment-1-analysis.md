n squared : n^2

```c++
double power (double base, unsigned int n){

	double rc=1;
	for(int i=n;i!=0;i--){
		rc=rc*base;
	}
	return rc;

}
```
