力竭了。忘记判 $n=1$ 挂成滚木了。

有点蠢，直接设 $f_{i,0/1/2/3,0/1/2/3}$ 表示考虑到第 $i$ 个数，第 $i$ 个数和第 $i+n$ 个数分别不匹配，和前面一个匹配，和后面一个匹配时的最大匹配数。同理，设 $g_{i,0/1/2/3,0/1/2/3}$ 表示其方案数。

转移是较为简单的。做一次转移是 $O(n)$ 的，每次转移要分讨大约 $11$ 次，常数非常非常大。

我们还需要枚举边界，再分讨 $11$ 次，常数非常非常非常大。

但是注意到我们枚举的边界情况其实可以非常少。具体地，找一个 `x` 尽可能多的一对作为起点即可。这样可以显著减少常数。实测这样可以将边界枚举的情况压到 $3$ 次及以下。（对于全 `o` 特判一下）

以及 $f,g$ 要滚动。否则随便就从 L1 滚到内存去了。

注意常数即可通过。代码屎山。

**记得特判 $n=1$，否则会挂成滚木。**

:::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
int const maxn=1e6;
int const mod=998244353;
int n;
int a[maxn*2+1];
int f[2][4][4];
int g[2][4][4];
int h[4][4];
int b[maxn*4+1];
inline void rmod(int &x){
	x-=x>=mod?mod:0;
}
int tj[4][4],tk[4][4],cnj[4],cnk[4];
void init(){
	for(int j=0;j<4;j++){
		cnj[j]=0;
		for(int jj=0;jj<4;jj++){
			if((j==1&&jj!=2)||(j!=1&&jj==2)){
				continue;
			}
			tj[j][cnj[j]++]=jj;
		}
	}
	for(int k=0;k<4;k++){
		cnk[k]=0;
		for(int kk=0;kk<4;kk++){
			if((k==1&&kk!=2)||(k!=1&&kk==2)){
				continue;
			}
			tk[k][cnk[k]++]=kk;
		}
	}
}
void calc(){
	int nw=1,ls=0;
	for(int i=2;i<=n;i++){
		nw^=1,ls^=1;
		for(int jj=0;jj<4;jj++){
			for(int kk=0;kk<4;kk++){
				f[nw][jj][kk]=-1e9;
				g[nw][jj][kk]=0;
			}
		}
		int ai=a[i],an=a[i+n];
		for(int j=0;j<4;j++){
			if(!ai&&j){
				continue;
			}
			int cj=cnj[j];
			for(int k=0;k<4;k++){
				if(!an&&k){
					continue;
				}
				if((j==3&&k!=3)||(k==3&&j!=3)){
					continue;
				}
				int hx=-1e9+1,su=0;
				int ck=cnk[k];
				for(int jx=0;jx<cj;jx++){
					int jj=tj[j][jx];
					for(int kx=0;kx<ck;kx++){
						int kk=tk[k][kx];
						if((jj==3&&kk!=3)||(kk==3&&jj!=3)){
							continue;
						}
						int v=f[ls][jj][kk];
						if(v>hx){
							hx=v;
							su=g[ls][jj][kk];
						}
						else if(v==hx){
							rmod(su+=g[ls][jj][kk]);
						}
					}
				}
				f[nw][j][k]=hx+(j==1)+(k==1)+(j==3&&k==3);
				g[nw][j][k]=su;
			}
		}
	}
}
char s[maxn*2+1];
int getrt(){
	int fx=1e9;
	int fc=0;
	for(int i=1;i<=n;i++){
		int rep=0;
		for(int j=0;j<4;j++){
			if(!a[i]&&j){
				continue;
			}
			for(int k=0;k<4;k++){
				if(!a[i+n]&&k){
					continue;
				}
				if((j==3&&k!=3)||(k==3&&j!=3)){
					continue;
				}
				rep++;
			}
		}
		if(rep<fx){
			fx=rep;
			fc=i;
		}
	}
	return fc;
}
int fx=-1,ans;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>s;
	int fl=1;
	for(int i=1;i<=n*2;i++){
		a[i]=s[i-1]=='o';
		b[i]=b[i+n*2]=a[i];
		fl&=a[i];
	}
	if(n==1){
		if(a[1]==1&&a[2]==1){
			cout<<"1 1";
		}
		else{
			cout<<"0 1";
		}
		return 0;
	}
	if(fl==1){
		int ff[3]={0,0,0};
		ff[1]=3;
		ff[2]=3;
		for(int i=3;i<=n;i++){
			ff[i%3]=((ff[(i-1)%3]+ff[(i-2)%3])-2*((i&1)^1))%mod;
		}
		cout<<n<<" "<<ff[n%3];
		return 0;
	}
	init();
	int rt=getrt();
	for(int i=1;i<=n*2;i++){
		a[i]=b[rt+i-1];
	}
	int ans=0;
	fx=-1;
	for(int j=0;j<4;j++){
		if(!a[1]&&j){
			continue;
		}
		for(int k=0;k<4;k++){
			if(!a[1+n]&&k){
				continue;
			}
			if((j==3&&k!=3)||(k==3&&j!=3)){
				continue;
			}
			for(int jj=0;jj<4;jj++){
				for(int kk=0;kk<4;kk++){
					f[1][jj][kk]=-1e9;
					g[1][jj][kk]=0;
				}
			}
			g[1][j][k]=1;
			f[1][j][k]=(j==1)+(k==1)+(j==3&&k==3);
			calc();
			int nw=(n&1);
			for(int jj=0;jj<4;jj++){
				for(int kk=0;kk<4;kk++){
					if((j==1&&kk!=2)||(kk==2&&j!=1)){
						continue;
					}
					if((k==1&&jj!=2)||(jj==2&&k!=1)){
						continue;
					}
					if((jj==3&&kk!=3)||(kk==3&&jj!=3)){
						continue;
					}
					int v=f[nw][jj][kk];
					if(v>fx){
						fx=v;
						ans=g[nw][jj][kk];
					}
					else if(v==fx){
						rmod(ans+=g[nw][jj][kk]);
					}
				}
			}
		}
	}
	cout<<fx<<" "<<ans;
	
	
	return 0;
}
```
:::
