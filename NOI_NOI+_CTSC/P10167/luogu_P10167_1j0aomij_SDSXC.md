其他部分都和其他题解差不多，主要区别在于固定 $x$ 然后 $O(n)$ 算出答案的部分，怎么大家都 dp 的这么复杂。

我们考虑固定了一个 $x$，$x$ 是一个 $y$ 位数。

考虑我们从前往后扫的时候会发生什么。

* 如果是一个数字，我们观察每一个式子形如 $a_1\times a_2\times a_3\dots a_t$ 然后 $a_t\gets 10a_t+z$，那么这个式子的值显然就会先乘以 $10$，然后再加上 $z\times a_1\times a_2\times a_3\dots a_{t-1}$。这提示我们需要维护两个数，一个是目前扫到的位置所有乘积的和 $Ans$，一个是所有乘积去掉最后一项的和 $Sum$，扫到一个数字 $z$ 是就做 $Ans\gets 10Ans+zSum$。

* 如果是一个 '?'，那么考虑这两个值会如何变化。首先，如果这意味填乘号，那么$Sum\gets Sum+Ans$，如果填 $x$，那么 $Ans\gets Ans\times 10^y+xSum$，注意这里的 $Sum$ 是修改前的。

代码大概长这样。别的部分和其他题解大差不差，就是枚举位数，前缀和，插值，不过多赘述。


```cpp
ll calc(ll x,int y){
	x%=p;
	ll sum=1ll,ans=0ll;
	for(int i=1;i<=n;i++){
		if(s[i]=='?'){
			ll tmp=sum;
			sum=(sum+ans)%p;
			ans=(ans*(pw[y]%p)+tmp*x)%p;
		}
		else{
			ans=(ans*10ll+sum*(s[i]-'0'))%p;
		}
	}
	return ans%p;
}
```
