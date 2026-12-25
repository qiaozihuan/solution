[题目传送门](https://www.luogu.com.cn/problem/P5215)

由于是对称的，因此我们只处理右上角这一部分。对于一层的图形，假设第 $i$ 行的长度为 $w_i$，那么 $w_i\le w_{i-1}$，即呈楼梯状，状态只有 66198 种，我们记为 $M$。接下来考虑 DP，记 $f_{i,j,S}$ 表示处理到第 $i$ 层，用了 $j$ 个物块，状态为 $S$ 的方案数，转移做一遍**高维前缀和**即可。时间复杂度 $\mathcal O(nlhM)$，需要卡常。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

bool st;
const int Mod=1e9+7;
const int M=66200;
int cnt;
int a[11];

#define mk make_pair
#define pii pair<ll,int>
#define fi first
#define se second

map<ll,ll>mp[11];

vector<pii >vec[11];

int dp[255][M];
int val[255][M],s[M];
 
inline int trans(int b[],int len){
	ll num=0;
	for(int i=1;i<=len;i++) num=num*10+(b[i]-1);
	return mp[len][num];
} 
inline ll trans2(int b[],int len){
	ll num=0;
	for(int i=1;i<=len;i++) num=num*10+(b[i]-1);
	return num;
} 
inline void form(ll num){
	int tot=0;
	if(!num) a[++tot]=1;
	while(num) a[++tot]=num%10+1,num/=10;
	reverse(a+1,a+tot+1);
}
void dfs(int x,int k){
	if(x>k){
		cnt++; int sm=0; ll o=trans2(a,k);
		for(int i=1;i<=k;i++) sm+=a[i];
		mp[k][o]=cnt; s[cnt]=sm; 
		vec[k].emplace_back(mk(o,cnt));
		return ;
	}
	if(x==1){
		a[1]=k;
		dfs(x+1,k); 
		return ;
	}
	for(int i=1;i<=a[x-1];i++) a[x]=i,dfs(x+1,k);
} 

int n,h;
int w[1010]; 
bool ed;

int main(){
//	cerr<<(&ed-&st)*1./1024/1024;
	
	scanf("%d%d",&n,&h);
	if(n%4){
		puts("0"); return 0;
	} 
	n/=4;
	
	for(int i=1;i<=h;i++) scanf("%d",&w[i]),w[i]/=2;
	for(int i=0;i<=10;i++) dfs(1,i);
	
	for(int i=0;i<=10;i++) sort(vec[i].begin(),vec[i].end());

	dp[0][2]=1; w[h+1]=1;
	vec[0].emplace_back(mk(2,0));
	for(int i=h;i;i--){
		int l=w[i+1]; 
		for(int j=0;j<=n;j++){
			for(auto k:vec[l]){
				val[j][k.se]=dp[j][k.se];
			}
		}
		
		for(int d=1;d<=l;d++){
			for(auto k:vec[l]){
				form(k.fi);
				if(a[d]!=0){
					a[d]--; int id=trans(a,l);
                    if(id)
					for(int j=0;j<=n;j++)
						val[j][k.se]=(val[j][k.se]+val[j][id]>=Mod?val[j][k.se]+val[j][id]-Mod:val[j][k.se]+val[j][id]);
				}
			}
		}
		
		memset(dp,0,sizeof dp);
		for(auto k:vec[w[i]]){
			int num=s[k.se];
			for(int j=num;j<=n;j++){
				form(k.fi);
				for(int r=1;r<=l;r++) a[r]=min(a[r],l);
				dp[j][k.se]=val[j-num][trans(a,l)];
			}
		}
		memset(val,0,sizeof val);
	}
	
	ll ans=0;
	for(auto k:vec[w[1]]){
		ans=(ans+dp[n][k.se])%Mod;
	}
	printf("%lld",ans);

	return 0;
}
/*
36 3
6
4
2
*/ 
```
