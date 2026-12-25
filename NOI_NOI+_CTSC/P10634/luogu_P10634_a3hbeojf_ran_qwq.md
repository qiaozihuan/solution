注意到两个字符串等价相当于离散化后相等，可以先把 $B$ 离散化，再判断 $A$ 每个长度为 $m$ 的子串是否与 $B$ 相等。

问题是如何动态维护每个子串离散化后的结果。考虑求每种字符会变成什么，可以动态维护每种字符个数来求，每个子串重构一遍。

设当前子串是 $[l,r]$。$i$ 离散化后变成 $c_i$，原来的哈希值是 $H$。那么离散化后 $i$ 对哈希的贡献会减去 $(i-c_i)$ 乘上 $\sum\limits_{j=l}^r[a_j=i]B^{r-j}$，其中 $B$ 是哈希的 base。而后面那一坨东西也可以动态维护：后面加一个字符、前面删一个字符、整体往左移一格。

算出所有子串离散化后的哈希值后，和 $B$ 离散化后哈希值比较一下即可。

时间复杂度 $O((n+m)s)$。

```cpp
int n,m,k,cnt,b[27],c[27],s[N],t[N]; ull ht,d[27],pw[N],hs[N]; vi v;
void bld() {cnt=0,mst(c,0); for(int i=1;i<=k;i++) cw(b[i],c[i]=++cnt);}
ull gt(int l,int r) {return hs[r]-hs[l-1]*pw[r-l+1];}
ull qry(int x) {ull r=gt(x-m+1,x); for(int i=1;i<=k;i++) r-=d[i]*(i-c[i]); return r;}
void QwQ() {
	n=rd(),m=rd(),k=rd(),pw[0]=1; for(int i=1;i<=n;i++) s[i]=rd(),pw[i]=pw[i-1]*B;
	for(int i=1;i<=m;i++) t[i]=rd(),b[t[i]]++; bld();
	for(int i=1;i<=n;i++) hs[i]=hs[i-1]*B+s[i]; for(int i=1;i<=m;i++) ht=ht*B+c[t[i]];
	mst(b,0); for(int i=1;i<=m;i++) b[s[i]]++; bld();
	for(int i=1;i<=m;i++) d[s[i]]+=pw[m-i]; cw(qry(m)==ht,v.pb(1));
	for(int i=m+1;i<=n;i++) {
		b[s[i-m]]--,b[s[i]]++,bld();
		for(int j=1;j<=k;j++) d[j]*=B; d[s[i-m]]-=pw[m],d[s[i]]++;
		cw(qry(i)==ht,v.pb(i-m+1));
	}
	wr(v.size(),"\n"); for(int x:v) wr(x,"\n");
}
```
