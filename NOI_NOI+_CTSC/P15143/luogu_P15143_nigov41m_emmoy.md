一道很好玩的交互题。

首先看到数据是随的就很耐人寻味。

我们观察样例解释可以发现我们可能可以通过运算从已知的答案推出位置的答案，比如说对于 $l\le x< r$，若 $f(l,x)\not=f(x+1,r)$，那么可以推出 $f(l,r)=\max(f(l,x),f(x+1,r))$，这是容易根据异或的性质发现的。

我们考虑将其换一个形式写出来，如对于 $x<l\le r$，若 $f(x,r)\not=f(x,l-1)$，那么 $f(l,r)=\max(f(x,r),f(x,l-1))$。

于是我们考虑一种策略：
- 从小到大枚举 $r$，再从小到大枚举 $l$，如果能算就算。否则向交互库询问。

交上去发现过了！！！

我们考虑证明一下这种方法的花费。

考虑对于一个区间 $[l,r]$，它的 $x<l$ 的取值共有 $l-1$ 种，由于数据是随的，于是每个 $x$ 合法和所有 $x$ 都不合法的概率是相等的，于是对于区间 $[l,r]$ 你需要向交互库询问的概率为 $1\over l$。

所以我们的期望花费可以由一下式子算出：
$$
\sum_{1\le l\le r\le n}{1\over l(r-l+1)}
$$
我们考虑枚举长度 $len=r-l+1$。
$$
\sum_{1\le len\le n}{1\over len}\sum_{l=1}^{n-len+1}{1\over l}
$$
显然
$$
\sum_{l=1}^{n-len+1}{1\over l}\le\sum_{l=1}^n{1\over l}
$$
于是大概就是 $\left(\sum_{i=1}^n{1\over i}\right)^2$ 量级的。

然后发现是调和级数形式，所以花费为 $\mathcal O((\ln n)^2)\approx 21$。

::::info[Code]
```cpp
void solve(){
	cin>>n;
	for(int r=1;r<=n;r++){
		for(int l=1;l<=r;l++){
			f[l][r]=1e3;
			for(int x=1;x<l;x++){
				if(f[x][r]!=f[x][l-1]) f[l][r]=max(f[x][r],f[x][l-1]);
			}
			if(f[l][r]==1e3) f[l][r]=ask(l,r);
		}
	}
	cout<<"!\n";
	for(int i=1;i<=n;i++){
		for(int j=i;j<=n;j++) cout<<f[i][j]<<" \n"[j==n];
	}
	cout.flush();
}
```
::::
