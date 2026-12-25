首先我们对题目式子进行一个移项。

$$
\sum\limits_{i=0}^{m-1}x'_i=x-\sum\limits_{i=0}^{m-1}x_{i\bmod n}\\
\sum\limits_{i=0}^{m-1}y'_i=y-\sum\limits_{i=0}^{m-1}y_{i\bmod n}
$$

右边可视作已知。因为要求每个 $|x'_i|+|y'_i|\le k$，为了让 $m$ 尽量小肯定要让 $|x'_i|+|y'_i|$ 尽量小的同时把 $k$ 卡满。结合题目背景感性理解一下，可知上面条件实际上等价于：

$$
\left|x-\sum\limits_{i=0}^{m-1}x_{i\bmod n}\right|+\left|y-\sum\limits_{i=0}^{m-1}y_{i\bmod n}\right| \le km
$$

现在怎么办呢。

------------

### 90pts

显而易见的是，直接做的话，你很难利用一些单调性之类的东西去快速二分求解。瓶颈在于 $\sum\limits_{i=0}^{m-1}x_{i\bmod n}$ 这玩意关于 $m$ 压根没有单调性。

但是如果令 $m=pn+q$，$\sum\limits_{i=0}^{m-1}x_{i\bmod n}=p\cdot(\sum\limits_{i=0}^{n-1} x_i)+\sum\limits_{i=0}^{q-1} x_i$ 的话，单调性就没那么玄学了。也就是如果我们每次只考虑模 $n$ 意义下同余的 $m$ 的话，两个绝对值里面的 $x-\sum\limits_{i=0}^{m-1}x_{i\bmod n}$ 和 $y-\sum\limits_{i=0}^{m-1}y_{i\bmod n}$ 就是个单增/单减的一次函数或者常数了，好处理很多。看看分组后有什么性质。

枚举 $q$，令 $cx=x-\sum\limits_{i=0}^{q-1} x_i,\ cy=y-\sum\limits_{i=0}^{q-1} y_i,\ sx=\sum\limits_{i=0}^{n-1} x_i,\ sy=\sum\limits_{i=0}^{n-1} y_i$。原不等式变为 $|cx-p\cdot sx|+|cy-p\cdot sy|\le (pn+q)k$。现在只有 $p$ 不知道。

画画图可以发现 $|cx-p\cdot sx|+|cy-p\cdot sy|-(pkn+qk)$ 这玩意是个关于 $p$ 的单谷函数（先单调不升后单调不降，应该可以这么叫吧），因为两个绝对值函数都是 V 字形，加起来再减个一次函数应该就是这样的。可以三分找到单谷函数极值点然后再二分前半段找到第一个 $\le 0$ 的位置。复杂度 $O(n\log V)$。

有一个很严重的问题是这个 $V$（三分上界）到底该取多少？

这个确实不太好确定……至少在 $V\le 10^{10}$ 的时候很明显会被卡，也过不去最后一个大样例。但是再往上 `long long` 就开不下了，所以我场上索性直接砸个 `__int128` 然后把 $V$ 开了 $10^{18}$。

理论复杂度确实挺对的，但是考虑一下三分+二分的常数和 0.5s 时限，还是算了吧，场上试了似乎跑过 $\sum n \le 10^5$ 都挺艰难的。

三分做法的好处是用这个函数的性质规避了几乎所有的分类讨论和 cornercase，除了三分上界之外就没有容易挂的地方了。

```cpp
ll n,k,ax,ay;
ll bx[N],by[N],smx[N],smy[N];
lll cx,cy,sx,sy,ans;
lll asb(lll x) { return x<0?-x:x; }
lll chk(lll mid,lll mod) {
	return asb(cx-mid*sx)+asb(cy-mid*sy)-k*(mid*n+mod);
}
void mian() {
	scanf("%lld%lld%lld%lld",&n,&k,&ax,&ay);
	ans=K;
	for (ll i=0;i<n;i++) scanf("%lld%lld",&bx[i],&by[i]);
	smx[0]=bx[0],smy[0]=by[0];
	for (ll i=1;i<n;i++) smx[i]=smx[i-1]+bx[i],smy[i]=smy[i-1]+by[i];
	sx=smx[n-1],sy=smy[n-1];
	for (ll mod=0;mod<n;mod++) {
		cx=ax-(mod?smx[mod-1]:0ll),cy=ay-(mod?smy[mod-1]:0ll);
		lll l=0,r=J,mid,res=J;
		while (l<r) {
			mid=l+r>>1;
			if (chk(mid,mod)<=chk(mid+1,mod)) r=mid;
			else l=mid+1;
		}
		if (chk(l,mod)<=0) {
			r=l,l=0;
			while (l<=r) {
				mid=l+r>>1;
				if (chk(mid,mod)<=0) res=mid,r=mid-1;
				else l=mid+1;
			}
			ans=min(ans,res*n+mod);
		}
	}
	if (ans==K) cout<<"-1\n";
	else write(ans),cout<<"\n";
}
```

现场认为满分做法是直接手动给这个函数分段，感觉根本调不对也想不到简单做法就扔掉没管了。

------------

### 100pts

让我们从 OIer 变成 MOer！还是那个式子 $|cx-p\cdot sx|+|cy-p\cdot sy|-(pkn+qk)\le 0$。

对绝对值相关情况的处理比较熟悉的话应该会想到，其实可以直接枚举那两个绝对值到底是怎么取的。

具体来说，枚举绝对值里面套的那两个东西的正负性，确定一下这时自变量 $p$ 的取值范围，就可以把那个绝对值扔掉当作普通一元一次不等式来处理了。四种情况加起来总共解十二个一元一次不等式即可。

封装一下确定一次函数自变量取值范围的函数，直接写就完了。复杂度变为 $O(n)$，可以过了。

```cpp
ll n,k,ax,ay;
ll bx[N],by[N],smx[N],smy[N];
lll cx,cy,sx,sy,ans;
void sol(lll a,lll b,lll c,lll &mnn,lll &mxn) {
	if (!a) { if (c==1&&b<0||c==-1&&b>0) mxn=min(mxn,-J); }
	else if (a<0) sol(-a,-b,-c,mnn,mxn);
	else {
		if (c==1) { if (b<0) mnn=max(mnn,-b/a+(-b%a!=0)); }
		else { if (b<=0) mxn=min(mxn,-b/a); else mxn=min(mxn,-J); }
	}
}
void cal(lll b,lll a,lll d,lll c,lll e,lll f,lll mod) {
	lll mnn=0,mxn=J;
	sol(a,b,1,mnn,mxn),sol(c,d,1,mnn,mxn);
	sol(a+c+e,b+d+f,-1,mnn,mxn);
	if (mnn<=mxn) ans=min(ans,mnn*n+mod);
}
void mian() {
	scanf("%lld%lld%lld%lld",&n,&k,&ax,&ay);
	ans=K;
	for (ll i=0;i<n;i++) scanf("%lld%lld",&bx[i],&by[i]);
	smx[0]=bx[0],smy[0]=by[0];
	for (ll i=1;i<n;i++) smx[i]=smx[i-1]+bx[i],smy[i]=smy[i-1]+by[i];
	sx=smx[n-1],sy=smy[n-1];
	for (ll mod=0;mod<n;mod++) {
		cx=ax-(mod?smx[mod-1]:0ll),cy=ay-(mod?smy[mod-1]:0ll);
		cal(cx,-sx,cy,-sy,-k*n,-k*mod,mod),cal(cx,-sx,-cy,sy,-k*n,-k*mod,mod);
		cal(-cx,sx,cy,-sy,-k*n,-k*mod,mod),cal(-cx,sx,-cy,sy,-k*n,-k*mod,mod);
	}
	if (ans==K) cout<<"-1\n";
	else write(ans),cout<<"\n";
}
```

~~感觉自己数学功底还是不太行，遇到那个绝对值方程第一反应就是用 OI 特产乱搞。~~
