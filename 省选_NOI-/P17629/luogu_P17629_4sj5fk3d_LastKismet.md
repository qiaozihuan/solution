拼好题。先考虑与，显然从高位往低位贪心，一位能为一仅当所有元素这一位均为一，那你发现，关心 $s$ 的 $\mathrm{highbit}$，这一位为 $0$ 的元素必然执行异或操作，反之必然不执行，因此要执行的元素集合是一定的。更进一步，对于 $s$ 为 $1$ 的其他位，这一位可以为 $1$ 仅当这一位为 $1$ 的元素集合与 $\mathrm{highbit}(s)$ 位完全一致，写一个异或哈希即可。

再考虑或，每一位只要存在一个 $1$ 就能为 $1$，也就是说为 $0$ 当且仅当操作的下标集合恰等于这一位为 $1$ 的下标集合，你发现下标集合至多有 $32$ 个，而操作方案有 $2^{len}$ 种，故而只要区间长度超过 $5$ 就必然存在一种选法使得 $s$ 的各为 $1$ 位或和均为 $1$，否则我们对每个询问跑一个 $2^{len}len$ 的暴力即可。

```cpp
const int N=5e5+5,W=31;

int n,q;
ll a[N];int kk[N];
struct qnode{int l,r;ll s;}qs[N];

auto rnd=mt19937_64(chrono::high_resolution_clock::now().time_since_epoch().count());
ull val[N],pre[N],ned[N],all[N];

ll ans[N];
namespace sol1{
	void work(){
		rep(i,1,q)read(qs[i].l,qs[i].r,qs[i].s),kk[i]=__lg(qs[i].s);
		rep(i,1,n)val[i]=rnd(),all[i]=all[i-1]^val[i];
		per(w,W,0){
			rep(i,1,n)pre[i]=pre[i-1]^(a[i]>>w&1?val[i]:0);
			rep(i,1,q){
				if(kk[i]<w){
					ans[i]|=ll((all[qs[i].r]^all[qs[i].l-1])==(pre[qs[i].r]^pre[qs[i].l-1]))<<w;
				}else if(kk[i]==w){
					ans[i]|=1ll<<w;
					ned[i]=pre[qs[i].r]^pre[qs[i].l-1];
				}else{
					if(qs[i].s>>w&1)ans[i]|=ll((pre[qs[i].r]^pre[qs[i].l-1])==(ned[i]))<<w;
					else ans[i]|=ll((all[qs[i].r]^all[qs[i].l-1])==(pre[qs[i].r]^pre[qs[i].l-1]))<<w;
				}
			}
		}
		ull ANS=0;
		rep(i,1,q)ANS+=1ull*i*ans[i];
		put(ANS);
	}
}
namespace sol2{
	void work(){
		rep(i,1,q){
			read(qs[i].l,qs[i].r,qs[i].s),kk[i]=__lg(qs[i].s);
			if(qs[i].r-qs[i].l+1<=5){
				int t=qs[i].r-qs[i].l+1;
				repl(s,0,1<<t){
					ll res=0;
					repl(j,0,t)res|=a[qs[i].l+j]^(qs[i].s*(s>>j&1));
					chmax(ans[i],res);
				}
			}
		}
		rep(i,1,n)val[i]=rnd(),all[i]=all[i-1]^val[i];
		per(w,W,0){
			rep(i,1,n)pre[i]=pre[i-1]^(a[i]>>w&1?val[i]:0);
			rep(i,1,q){
				if(qs[i].r-qs[i].l+1>5){
					if(qs[i].s>>w&1)ans[i]|=1ll<<w;
					else ans[i]|=ll(!!(pre[qs[i].r]^pre[qs[i].l-1]))<<w;
				}
			}
		}
		ull ANS=0;
		rep(i,1,q)ANS+=1ull*i*ans[i];
		put(ANS);
	}
}
```
