为什么你们的暴力做法都做的这么麻烦？？？给一个常数很小的不用 sosdp 的非常好想的 $O(2^{n+m}(n+m))$。不过好像已经有题解提过这个做法？

显然选的行和列全涂黑是不劣的对吧，那么你要算的其实就是只保留行的某个子集、列的某个子集的情况下满足题意的四元组对数。

那你不妨类比矩阵求和，套个二维前缀和。具体来说，把行集 $S$，列集 $T$ 中最后一行和最后一列扣掉，把之前的结果加起来做类似二维前缀和那个东西，就是 $S$ 扣 $T$ 不扣、加上 $S$ 不扣 $T$ 扣、减去 $S,T$ 不扣，最后还需加上固定右下角在最后一行最后一列的贡献。

这个东西直接枚举吧，枚举另外一个点在哪（枚举同行/同列，看 $S,T$ 哪边 $\text{popcount}$ 少就枚举哪边），预处理出某个行/列集中，固定两行/列的情况下 $(0,1)/(1,0)$ 的方案数即可。

分析下复杂度，应该是 $O(2^nn^3+2^{2n}n)$ 的（默认 $n,m$ 同阶）。由于只需枚举有值的部分，因此常数很小足以无压力通过。

```cpp
//对了，记得用 c++98 交
#include<bits/stdc++.h>
using namespace std;
const int N=12;
const int M=(1<<N)+5;
#define ull unsigned long long
int n,m,k;
int c[N][N];
int popc[M],lg[M];
int col[N][N][M][2],row[N][N][M][2],sum[M][M];
ull cnt[N*N*N*N+5];
int lowbit(int x){
	return x&(-x);
}
ull qpow(ull x,int y){
	ull res=1;
	while(y){
		if(y&1) res=res*x;
		x=x*x,y>>=1;
	}
	return res;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	for(int s=0;s<(1<<N);s++){
		popc[s]=0;
		for(int i=0;i<12;i++) if((s>>i)&1) popc[s]++;
	}
	for(int i=2;i<(1<<N);i++) lg[i]=lg[i/2]+1;
	int T;
	cin>>T;
	while(T--){
		cin>>n>>m>>k;
		for(int i=0;i<n;i++) for(int j=0;j<m;j++) cin>>c[i][j];
		for(int i=0;i<n*m*n*m;i++) cnt[i]=0;
		for(int i=0;i<n;i++){
			for(int j=0;j<n;j++){
				if(i==j) continue;
				for(int s=0;s<(1<<m);s++){
					col[i][j][s][0]=col[i][j][s][1]=0;
					for(int k=0;k<m;k++){
						if(!((s>>k)&1)) continue;
						col[i][j][s][0]+=(c[i][k]==0&&c[j][k]==1);
						col[i][j][s][1]+=(c[i][k]==1&&c[j][k]==0);
					}
				}
			}
		}
		for(int i=0;i<m;i++){
			for(int j=0;j<m;j++){
				if(i==j) continue;
				for(int s=0;s<(1<<n);s++){
					row[i][j][s][0]=row[i][j][s][1]=0;
					for(int k=0;k<n;k++){
						if(!((s>>k)&1)) continue;
						row[i][j][s][0]+=(c[k][i]==0&&c[k][j]==1);
						row[i][j][s][1]+=(c[k][i]==1&&c[k][j]==0);
					}
				}
			}
		}
		for(int s=0;s<(1<<n);s++){
			for(int t=0;t<(1<<m);t++){
				sum[s][t]=0;
				if(popc[s]<=1||popc[t]<=1){
					cnt[0]++;
					continue;
				}
				int s_=(s^lowbit(s)),t_=(t^lowbit(t));
				sum[s][t]=sum[s_][t]+sum[s][t_]-sum[s_][t_];
				if(popc[s]<=popc[t]){
					int pos1=lg[lowbit(s)],pos=lg[lowbit(t)];
					while(s_){
						int pos2=lg[lowbit(s_)];
						int x=c[pos1][pos],y=c[pos2][pos];
						if(x==1&&y==0) sum[s][t]+=col[pos1][pos2][t_][0];
						else if(x==0&&y==1) sum[s][t]+=col[pos1][pos2][t_][1];
						s_^=lowbit(s_);
					}
				}else{
					int pos1=lg[lowbit(t)],pos=lg[lowbit(s)];
					while(t_){
						int pos2=lg[lowbit(t_)];
						int x=c[pos][pos1],y=c[pos][pos2];
						if(x==1&&y==0) sum[s][t]+=row[pos1][pos2][s_][0];
						else if(x==0&&y==1) sum[s][t]+=row[pos1][pos2][s_][1];
						t_^=lowbit(t_);
					}					
				}
				cnt[sum[s][t]]++;
			}
		}
		ull ans=0;
		for(int i=0;i<n*m*n*m;i++) ans+=qpow(cnt[i],k);
		cout<<ans<<'\n';
	}
	return 0;
}
```
