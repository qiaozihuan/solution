前置知识：[LGV 引理](https://oi-wiki.org/graph/lgv/)。

先不要看作去 $(n,m)$ 然后回来，看作两个人 A 和 B 去 $(n,m)$ 然后路径不交。

根据 LGV 引理，答案就是 $(2,1)$ 走到 $(n,m-1)$，$(1,2)$ 走到 $(n-1,m)$ 方案数，减去 $(2,1)$ 走到 $(n-1,m)$，$(1,2)$ 走到 $(n,m-1)$ 方案数。

那么我们把路径不交的限制去掉了。

我们把景点中的 $(1,1)$ 和 $(n,m)$ 去掉，加入 $(1,2),(2,1),(n-1,m)$ 和 $(n,m-1)$ 并排序。

参观肯定是按照第一维从小到大，第二维从小到大顺序参观。如果我们按照顺序 dp，设 $f_{i,j}$ 为走完了 $1\sim\max(i,j)$ 的景点，A 在景点 $i$，B 在景点 $j$ 的方案数。令 $t=\max(i,j)+1$，有转移：

- A 参观 $t$，$f_{i,j}\cdot\binom{x_t-x_i+y_t-y_i}{x_t-x_i}\leftarrow f_{t,j}$。
- B 参观 $t$，$f_{i,j}\cdot\binom{x_t-x_j+y_t-y_j}{x_t-x_j}\leftarrow f_{i,t}$。

答案为 $(f_{k,l}-f_{l,k})\cdot2$，这里 $l$ 是 $(n-1,m)$ 的下标。乘 $2$ 是因为 A 和 B 可以互换。注意处理一下 $(1,2)$ 右边的点。

预处理组合数可做到 $O(n+k^2)$。

```cpp
int n,m,k,a[M],b[M],fc[N],ifc[N],f[M][M]; pii p[M]; set<pii> st; map<pii,int> mp;
il int c(int x,int y) {return x<0||y<0||x<y?0:vmul(fc[x],vmul(ifc[y],ifc[x-y]));}
il int gt(int x,int y) {return c(p[y].fir-p[x].fir+p[y].sec-p[x].sec,p[y].fir-p[x].fir);}
void QwQ() {
	n=rd(),m=rd(),k=rd();
	fc[0]=1;
	for(int i=1;i<=N-10;i++) fc[i]=vmul(fc[i-1],i);
	ifc[N-10]=qpow(fc[N-10],MOD-2);
	for(int i=N-11;~i;i--) ifc[i]=vmul(ifc[i+1],i+1);
	for(int i=1;i<=k;i++) {
		p[i]={rd(),rd()};
		if(p[i]==pii{1,1}||p[i]==pii{n,m}) i--,k--;
		else st.insert({p[i].fir,p[i].sec});	
	}
	auto ad=[&](pii t) {if(!st.count(t)) p[++k]=t;};
	ad({1,2}),ad({2,1}),ad({n-1,m}),ad({n,m-1}),sort(p+1,p+1+k);
	for(int i=1;i<=k;i++) mp[p[i]]=i; f[mp[{2,1}]][mp[{2,1}]-1]=1;
	for(int i=1;i<=k;i++) for(int j=1;j<=k;j++)
		cadd(f[max(i,j)+1][j],vmul(f[i][j],gt(i,max(i,j)+1))),cadd(f[i][max(i,j)+1],vmul(f[i][j],gt(j,max(i,j)+1)));
	wr(vmul(vsub(f[k][mp[{n-1,m}]],f[mp[{n-1,m}]][k]),2),"\n");
}
```
