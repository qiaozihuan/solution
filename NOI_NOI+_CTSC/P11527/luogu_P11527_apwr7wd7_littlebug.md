当**有效**操作的数量非常有限时，分块是一个很好的选择。

不过细节还是太多了。

## Solution

注意到当 $a_i$ 的质因数足够丰富的时候，$\gcd(i,a_i) = i$，所以考虑记录每个 $i$ 剩余的（即 $a_i$ 没有的）因数，过程中顺便可以维护 gcd。

因为 $c_i$ 与 $n$ 同阶，于是先预处理出值域内所有数的质因数。然后维护一个 tag，$f_{i,j}$ 表示块 $i$ 内的第 $j$ 个质因数是否还有剩余。这样就可以避免很多的无效操作了。

每次修改散块暴力，整块看看 $k$ 的质因数在块 $i$ 有没有剩余，如果有就直接重构，没有就打上乘法 tag。

关于查询，可以维护 $nxt_i$ 表示 $i$ 往后延伸到的第一个块外的位置，$s_i$ 表示 $i$ 在块内延伸到的所有数之和，这两个东西显然后缀扫一遍就可以算出来。

复杂分析度（均从整体考虑）：

- 修改：
  - 散块显然是 $O(q \times B)$。
  - 整块可以从每个质因数产生了多少贡献这个角度来考虑，直观感觉就是 ln ln 的，具体分析见[这篇题解](https://www.luogu.com.cn/article/y288ujii)。复杂度 $O(B \times n \ln \ln n)$。
- 查询显然是 $O(q \times \frac n B)$。

所以 $B = \sqrt {n \ln \ln n}$ 最优，不过这题很良心，一点也不卡常，$\sqrt n$ 也能过。

## Code

注意散块操作的时候，$f_{i,j}$ 应该在整个块判断，而不是只看被操作的部分，也不知道谁因为这个调了 3days。

```cpp
bitset <N+100> isp;
vector <int> ps,fac[N+100];
il void get_primes(int n)
{
	isp=0,clr(ps);
	rep(i,2,n)
	{
		isp[i] || (ps.pb(i),fac[i].pb(i),1);
		for(int j=0;j<ps.size() && i*ps[j]<=n;++j)
		{
			isp[i*ps[j]]=1,(fac[i*ps[j]]=fac[i]).pb(ps[j]);
			if(!(i%ps[j])) break;
		}
	}
}
inline int gcd(int a,int b){if(!(a|b)) return a?a:b; while(b^=a^=b^=a%=b); return a;}

const int B=250;
int n,q,a[N],bl[N],L[N/B+5],R[N/B+5],s[N],nxt[N],tag[N/B+5],g[N],pid[N+100];
bitset <22100> f[N/B+5];
map <int,int> c[N],cbl[N/B+5];

il void reset(int l,int r,int k,bool op)
{
	int id=bl[l];
	
	if(k>0)
	{
		if(l==L[id] && r==R[id]) tag[id]=mod_(tag[id]*k);
		else 
		{
			rep(i,l,r) a[i]=mod_(a[i]*k);
			op=1;
		}
		
		for(auto p:fac[k]) if(f[id][pid[p]])
		{
			op=1;
			rep(i,l,r) if(c[i].count(p))
			{
				--c[i][p],--cbl[id][p],g[i]*=p;
				c[i][p] || c[i].erase(p);
			}
			f[id][pid[p]]=cbl[id][p];
			cbl[id][p] || (cbl[id].erase(p));
		}
	}
	
	if(op) rpe(i,R[id],L[id])
	{
		nxt[i]=(i+g[i]>R[id] ? i+g[i] : nxt[i+g[i]]);
		s[i]=(i+g[i]>R[id] ? a[i] : mod_(a[i]+s[i+g[i]]));
	}
}

il void upd(int l,int r,int k)
{
	if(bl[l]==bl[r]) return reset(l,r,k,0);
	
	reset(l,R[bl[l]],k,0),reset(L[bl[r]],r,k,0);
	rep(i,bl[l]+1,bl[r]-1) reset(L[i],R[i],k,0);
}

il int query(int x)
{
	int ans=0;
	while(x<=n) add(ans,mod_(s[x]*tag[bl[x]])),x=nxt[x];
	return ans;
}

il void solve()
{
	read(n,q),_::r(a,n);
	
	rep(i,1,n) bl[i]=(i+B-1)/B;
	rep(i,1,bl[n]) L[i]=(i-1)*B+1,R[i]=i==bl[n]?n:i*B,tag[i]=1;
	
	get_primes(N+50);
	rep(i,0,(int)ps.size()-1) pid[ps[i]]=i+1;
	rep(i,1,n)
	{
		g[i]=gcd(i,a[i]);
		for(auto p:fac[i/g[i]]) ++c[i][p],++cbl[bl[i]][p],f[bl[i]][pid[p]]=1;
	}
	rep(i,1,bl[n]) reset(L[i],-1,-1,1);
	
	int op,l,r,k;
	while(q--)
	{
		read(op);
		if(op==1) read(l,r,k),upd(l,r,k);
		else read(k),write(query(k),'\n');
	}
}
```

---

华风夏韵，洛水天依！
