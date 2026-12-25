考虑对 $m$ 个开关关系连边。

如果连出来是一个**二分图**，那么经典 trick，把**相邻相同**操作，通过**奇偶取反**变换，转化为**相邻不同**的交换操作。

那么变化后的原图一共有 $bcnt$ 个黑点， $wcnt$ 个白点，那么答案就是 $\binom{bcnt+wcnt}{bcnt} $，即可以任意排列黑点。

证明：考虑把某个黑点 $w_i$ 移至 $target_i$，如果中间没有黑点，那么直接移到；否则就相当于“穿透”。

如果不是二分图呢？

那么这类图我们看作，二分图上加几条“竖边”，用来给同一边两个相同颜色的点变色。

因为存在一个奇环至少有 $3$ 个点，所以至少有一对相同的颜色，一定可以操作。

假设现在有 $wcnt$ 个黑点，我们就可以把两个相同颜色的点先移到“竖边”两端，$wcnt\to wcnt\pm2$。显然 $wcnt$ 相同奇偶性都可以取到。那么总贡献就是 $2^{wcnt+bcnt-1}$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
const int mod=1e9+7;

const int N=8e5+5;
int c[N];
vector<int> v[N];
int n,m;

int col[N];
int jc[N],inv[N];
int fpow(int a,int b){
	int res=1;
	while(b){
		if(b&1) res=res*a%mod;
		b>>=1;
		a=a*a%mod;
	}
	return res;
}

int wcnt=0,bcnt=0;
bool is=true;
int C(int n,int m){
	return jc[n]*inv[m]%mod*inv[n-m]%mod;
}

void dfs(int x,int C){
	col[x]=C;
	if(col[x]==1){
		if(c[x]==1) wcnt++;
		else bcnt++;		
	}else{
		if(c[x]==1) bcnt++;
		else wcnt++;			
	}

	
	for(int node:v[x]){
		if(!col[node]) dfs(node,3-C);
		else if(col[node]==col[x]){
			is=false;
		}
	}
}

void solve(){

	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>c[i];
	}
	
	for(int i=1;i<=m;i++){
		int x,y;
		cin>>x>>y;
		v[x].push_back(y);
		v[y].push_back(x);
	}
	
	int ans=1;
	for(int i=1;i<=n;i++){
		if(!col[i]){
			wcnt=0,bcnt=0;
			is=true;
			dfs(i,1);
//			cout<<"i="<<i<<" is="<<is<<" w="<<wcnt<<" b="<<bcnt<<endl;
			if(is) ans=ans*C(wcnt+bcnt,wcnt)%mod;
			else ans=ans*fpow(2,wcnt+bcnt-1)%mod;
		}
	}
	
	cout<<ans<<endl;
}
signed main(){
	jc[0]=1;
	for(int i=1;i<=800000;i++) jc[i]=jc[i-1]*i%mod;
	for(int i=0;i<=800000;i++) inv[i]=fpow(jc[i],mod-2);
	int T=1;
//    scanf("%d",&T);
	while(T--) solve();
	return 0;
}


```
