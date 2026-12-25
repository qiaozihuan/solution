题意可以被转化为：求元素和为 $n$ 的可重集的数量。

我们来考虑两种做法。

做法一：

> 设 $f_{i,j}$ 表示当可重集内的元素都不大于 $i$ 且和为 $j$ 时可重集的数量，考虑当前可重集内是否有值为 $i$ 的元素即可得到转移方程：
> 
> $$
> f_{i,j}=f_{i-1,j}+f_{i,j-i}
> $$
> 
> 答案即为 $f_{n,n}$。

做法二：

> 考虑两种操作：
>
> - 向可重集中添加一个值为 $1$ 的元素；
> - 将可重集中所有元素的值都增加 $1$。
>
> 这两种操作实际上刻画了一种可重集的生成方式。我们可以利用这两种操作进行 dp 的转移。
>
> 设 $g_{i,j}$ 表示当可重集的大小为 $i$ 且元素和为 $j$ 时可重集的数量，考虑上一次操作进行了第一种操作还是第二种操作即可得到转移方程:
>
> $$
> g_{i,j}=g_{i-1,j-1}+g_{i,j-i}
> $$
>
> 答案即为 $\sum\limits_{k=0}^n g_{k,n}$。

这两种做法的时间复杂度均为 $\mathcal O(n^2)$，考虑优化。

设 $B=\left\lfloor\sqrt n\right\rfloor$，我们可以将可重集拆成两部分，第一部分只包含值小于 $B$ 的元素，第二部分只包含值大于等于 $B$ 的元素。

对于第一部分，我们可以直接使用做法一解决。由于可重集中的元素都不大于 $B$，所以这部分的时间复杂度为 $\mathcal O(nB)=\mathcal O(n\sqrt n)$。

对于第二部分，我们可以把做法二中的「向可重集中添加一个值为 $1$ 的元素」改为「向可重集中添加一个值为 $B$ 的元素」，并将转移方程修改为：

$$
g_{i,j}=g_{i-1,j-B}+g_{i,j-i}
$$

由于可重集中的元素都大于等于 $B$，所以可重集中最多有 $\left\lfloor\dfrac n B\right\rfloor$ 个元素，这部分的时间复杂度为 $\mathcal O\left(\dfrac {n^2} B\right)=\mathcal O(n\sqrt n)$。

最后，我们只需要枚举第一部分中元素的和 $c$，将答案加上 $f_{B-1,c}\times\sum\limits_{k=0}^{\lfloor\frac n B\rfloor}g_{k,n-c}$ 即可。

```c++
const int N=1e5+5,V=320;
int n,p,b,f[V][N],g[V][N],ans;
void add(int &a,int b){
	a+=b;
	if(a>=p) a-=p;
}
void solve(){
	cin>>n>>p;
	if(p==1) return cout<<0<<endl,void();
	if(n==1) return cout<<1<<endl,void();
	b=ceil(sqrt(n));
	f[0][0]=1;
	for(int i=1;i<b;i++){
		for(int j=0;j<=n;j++){
			f[i][j]=f[i-1][j];
			if(j>=i) add(f[i][j],f[i][j-i]);
		}
	}
	g[0][0]=1;
	for(int i=1;i<=n/b;i++){
		for(int j=b;j<=n;j++){
			g[i][j]=g[i-1][j-b];
			if(j>=i) add(g[i][j],g[i][j-i]);
		}
	}
	for(int c=0;c<=n;c++) for(int k=0;k<=n/b;k++) add(ans,1ll*f[b-1][c]*g[k][n-c]%p);
	cout<<ans<<endl;
}
```
