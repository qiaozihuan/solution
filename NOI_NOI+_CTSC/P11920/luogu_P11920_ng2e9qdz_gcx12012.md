### 前言
这篇题解介绍的是 $K=66061$ 的解法。

做这题的时候没注意到更优的解法，对着 $O(TK\lg V)$ 还有大常数的代码卡了一上午。
### Solution
首先考虑计数 $x\to f(x)$，但是直接对着 $x$ 做数位 dp 比较困难。

我们发现 $f(x)$ 的形式为 $2^x3^y5^z7^w$，其中 $x,y,z,w$ 均为非负整数。然后写个暴力发现 $f(x)$ 的取值只有 $K=66061$ 种，于是考虑对以上形式进行 dp。

不难设 $f_{i,x,y,z,w,0/1}$ 表示当前考虑到前 $i$ 位，$f(x)=2^x3^y5^z7^w$，$x$ 的前 $i$ 位是否等于 $n$ 的前 $i$ 位来进行 dp，一次转移大概是 10 倍常数。

但是讨论该位是否填 0 比较麻烦，此时我们发现：$ans_0=n-\sum_{i=1}^9 ans_i$，于是只需要枚举 1 到 9 即可。

但是还是过不去，此时发现当 $i$ 固定且最后一维为 1 时，只有一组 $(x,y,z,w)$ 对应值不为 0 的 $f$，于是我们把最后一维为 1 的转移单独拿出来做即可。

稍微卡卡常就可以过了，码量有点大，看看就行。
### Code
```
#include<bits/stdc++.h>
#include<cmath>
#define ll long long
#define ld long double
#define ull unsigned long long
#define lll __int128
#define N 1000010
#define ls x<<1
#define rs x<<1|1
#define lson ls,l,mid
#define rson rs,mid+1,r
#define For(i,a,b) for(short i=a;i<=b;++i)
#define Rof(i,a,b) for(short i=a;i>=b;--i)
#define mk make_pair
#define pb emplace_back
#define pii pair<ll,ll>
#define pque priority_queue
#define fi first
#define se second

using namespace std;
ll f[2][64][40][28][25][2];//cnt2 cnt3 cnt5 cnt7 islim
ll T,n;

ll read(){
    ll x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
ll mul[64][40][28][25];
short g[64][40][28][25];
ll ans[10];
ll shi[20],pre[21][4];
short add[10][4]={{0,0,0,0},{0,0,0,0},{1,0,0,0},{0,1,0,0},{2,0,0,0},{0,0,1,0},{1,1,0,0},{0,0,0,1},{3,0,0,0},{0,2,0,0}};
int w[21],pcnt=0;
void sol(){
	int op=0;
	For(p2,0,63){
		if(mul[p2][0][0][0]>n) break;
		For(p3,0,39){
			if(mul[p2][p3][0][0]>n) break;
			For(p5,0,27){
				if(mul[p2][p3][p5][0]>n) break;
				For(p7,0,24){
					if(mul[p2][p3][p5][p7]>n) break;
					f[0][p2][p3][p5][p7][0]=f[0][p2][p3][p5][p7][1]=f[1][p2][p3][p5][p7][0]=f[1][p2][p3][p5][p7][1]=0;
				}
			}
		}
	}
	int is=1;
	For(i,1,w[1]-1) f[0][add[i][0]][add[i][1]][add[i][2]][add[i][3]][0]++;
	if(w[1]) For(i,w[1],w[1]) f[0][add[i][0]][add[i][1]][add[i][2]][add[i][3]][1]++;
	For(S,1,pcnt-1){
		if(!w[S+1]) is=0; 
		//cout<<pre[S]<<endl;
		For(p2,0,63){
			if(mul[p2][0][0][0]>shi[S]) break;
			For(p3,0,39){
				if(mul[p2][p3][0][0]>shi[S]) break;
				For(p5,0,27){
					if(mul[p2][p3][p5][0]>shi[S]) break;
					For(p7,0,24){
						if(mul[p2][p3][p5][p7]>shi[S]) break;
						if(f[op][p2][p3][p5][p7][0]) For(i,1,9) f[op^1][p2+add[i][0]][p3+add[i][1]][p5+add[i][2]][p7+add[i][3]][0]+=f[op][p2][p3][p5][p7][0];
						f[op][p2][p3][p5][p7][0]=0;
					}
				}
			}
		}
		if(is) For(i,1,w[S+1]-1) f[op^1][pre[S][0]+add[i][0]][pre[S][1]+add[i][1]][pre[S][2]+add[i][2]][pre[S][3]+add[i][3]][0]+=f[op][pre[S][0]][pre[S][1]][pre[S][2]][pre[S][3]][1];
		if(is) For(i,w[S+1],w[S+1]) f[op^1][pre[S][0]+add[i][0]][pre[S][1]+add[i][1]][pre[S][2]+add[i][2]][pre[S][3]+add[i][3]][1]+=f[op][pre[S][0]][pre[S][1]][pre[S][2]][pre[S][3]][1];
		For(i,1,9) f[op^1][add[i][0]][add[i][1]][add[i][2]][add[i][3]][0]++;
		f[op][pre[S][0]][pre[S][1]][pre[S][2]][pre[S][3]][1]=0;
		op^=1;
	}
	fill(ans,ans+10,0);
	For(p2,0,63){
		if(mul[p2][0][0][0]>n) break;
		For(p3,0,39){
			if(mul[p2][p3][0][0]>n) break;
			For(p5,0,27){
				if(mul[p2][p3][p5][0]>n) break;
				For(p7,0,24){
					if(mul[p2][p3][p5][p7]>n) break;
					ans[g[p2][p3][p5][p7]]+=f[op][p2][p3][p5][p7][0]+f[op][p2][p3][p5][p7][1];
				}
			}
		}
	}
	ans[0]=n;
	For(i,1,9) ans[0]-=ans[i];
	For(i,0,9) cout<<ans[i]<<' ';
	cout<<endl;
}
short calc(ll x){
	if(x<10) return x;
	ll now=x,prod=1;
	while(now){
		prod*=(now%10);
		now/=10;
	}
	return calc(prod);
}

int main()
{
    //freopen("game.in","r",stdin);
    //freopen("game.out","w",stdout);
    For(p1,0,63){
    	For(p2,0,39){
    		For(p3,0,27){
    			For(p4,0,24){
    				mul[p1][p2][p3][p4]=2e18;
				}
			}
		}
	}
    shi[0]=1;
    For(i,1,18) shi[i]=shi[i-1]*10;
    ll now1=1;
	For(p2,0,63){
		if(now1>shi[18]) break;
		ll now2=now1;
		For(p3,0,39){
			if(now2>shi[18]) break;
			ll now3=now2;
			For(p5,0,27){
				if(now3>shi[18]) break;
				ll now4=now3;
				For(p7,0,24){
					if(now4>shi[18]) break;
					g[p2][p3][p5][p7]=calc(now4);
					mul[p2][p3][p5][p7]=now4;
					now4*=7;
				}
				now3*=5;
			}
			now2*=3;
		}
		now1*=2;
	}
    T=read();
    ll in[1010];
    For(i,1,T) in[i]=read();
    For(i,1,T){
    	n=in[i];
    	ll now=n;
    	pcnt=0;
    	while(now){
    		w[++pcnt]=now%10;
    		now/=10;
		}
		reverse(w+1,w+pcnt+1);
		For(j,1,pcnt){
			For(k,0,3){
				pre[j][k]=pre[j-1][k]+add[w[j]][k];
			}
		}
    	sol();
	}
   	return 0;
}
/*

*/
```
