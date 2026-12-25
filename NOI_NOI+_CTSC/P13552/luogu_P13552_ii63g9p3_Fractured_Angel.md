首先肯定是先与后加，因为 $(a \operatorname{AND} b)+c \geq (a+b) \operatorname{AND} c$。那么问题转化为把 $a$ 划分为 $k$ 个非空集合，每个集合权值为按位与，最大化权值和。

考虑从高位往低位贪心。设这一位有 $c$ 个 $1$。分类讨论：

- $c<k$：让所有这一位为 $1$ 的各自一个集合，加上贡献并删数，剩下的随便弄，反正都是 $0$。然后转化为 $k$ 更小数更少的问题，再考虑下一位。

- $c \geq k$：如果全是 $1$：直接算这一位贡献即可。否则，至少有一个 $0$，最多只能让 $k-1$ 个集合全 $1$ 有贡献，剩下的一个集合把 $0$ 全放进去，由于必须绑定到一组，所以干脆直接按位与成一个数。最后再放回去。

算完贡献要消除这一位，不然会对后面算其他贡献有影响。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define fr for
#define cntinue continue
#define vd void
#define flt float
#define duble double
#define lg long
#define vct vector
#define pq priority_queue
#define cut cout
#define ppp pop
#define ump unordered_map
#define uset unordered_set
#define tp top
#define frt front
#define ppb pop_back
#define iis ios
#define sws sync_with_stdio
using namespace std;
void debug(int u){
	cerr<<u<<"-\n";
}
inline int read(){
	int x=0,f=0;char ch=getchar();
	while(ch<'0'||ch>'9'){
		f|=ch=='-';
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	return f?-x:x;
}
constexpr int N=200007;
signed main(){
//	freopen("T.in","r",stdin);
//	freopen("T.out","w",stdout);
	int T=read();
	while(T--){
		vct<int>a;
		int n=read(),k=read();
		fr(int i=1;i<=n;i++){
			int x=read();a.push_back(x);
		}int ans=0;
		fr(int i=30;~i;i--){
			int popc=0;
			fr(auto v:a){
				if((v>>i)&1)popc++;
			}
			if(popc<k){
				vct<int>tmp;
				fr(auto v:a){
					if((v>>i)&1){
						k--;ans+=v;
					}
					else tmp.push_back(v);
				}
				a=tmp;
			}
			else{
				if(popc==a.size()){
					ans+=(1<<i)*k;
					fr(auto &v:a){
						v^=(1<<i);
					}
				}
				else{vct<int>tmp;
				int t=(1<<30)-1;
					ans+=(1<<i)*(k-1);
					fr(auto v:a){
						if((v>>i)&1){
							tmp.push_back((v^(1<<i)));
						}
						else t&=v;
					}a=tmp;if(t!=((1<<30)-1))a.push_back(t);
				}
				
			}
		}printf("%lld\n",ans);
	} 
	return 0;
}

```

:::
