比较简单的题。

考虑序列长度在小于 $m$ 前只会有 $\log m$ 轮，于是可以直接模拟到序列长度大于等于 $m$ 后，我们只需要保留前 $m$ 位，而且再进行操作序列就会变成 $p_1 p_2\dots p_xp_1p_2\dots p_{m-x}$ 这样的。

由于原串可以被分为若干个上一个序列的前缀。于是我们考虑从后往前做，去寻找最后的序列中每一段应该对应的当前操作后的哪一段，直到序列序列长度小于 $m$，考虑使用 set 维护最后的序列被分为多少段这个序列的前缀，每次将长度大于 $x$ 的前缀拆成两段，然后还原是容易的。

## Code
```cpp
int n,m,Q;
int p[N*2];
int tot;
int OP[N];
int L[N],R[N];
int Siz[N];
void dfs(int x){
	if(!L[x]){
		For(i,1,Siz[x]) printf("%lld ",p[i]);
		return;
	}dfs(L[x]),dfs(R[x]);
}
int q[N*2];
int z[N],cnt;
signed main(){
//	freopen("P15776.in","r",stdin);
//	freopen("P15776.out","w",stdout);
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	n=read(),m=read(),Q=read();
	For(i,1,n) p[i]=i;
	n=min(n,m);
	int B=0;
	For(i,1,Q){
		int x=read();OP[i]=x;
		if(x>m) continue;
		if(n<m&&x<=n){
			For(i,1,n) q[i]=p[i];
			int tot=0;
			For(i,1,x)p[++tot]=q[i];
			For(i,1,n)p[++tot]=q[i];
			For(i,x+1,n)p[++tot]=q[i];
			n=min(n*2,m);
			B=i;
		}
	}
	multiset<pii>S;
	int tot=0;
	S.insert({n,++tot});Siz[tot]=n;
	Rof(i,Q,B+1){
		cnt=0;
		while(1){
			auto p=S.lower_bound({OP[i]+1,0});
			if(p!=S.end()){
				int x=(*p).fi,id=(*p).se;
				S.erase(S.find(*p));
				L[id]=++tot;Siz[tot]=OP[i];
				z[++cnt]=tot;
				R[id]=++tot;
				Siz[tot]=x-OP[i];
				z[++cnt]=tot;
			}else break;
		}
		For(i,1,cnt) S.insert({Siz[z[i]],z[i]});
	}
	dfs(1); 
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}

```
