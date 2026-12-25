看到静态区间查询首先想想猫树。

考虑对于每个区间记录 $f_{i,j}$ 表示以数 $i$ 开头，数 $j$ 结尾的不下降子序列数量。

然后可以滚一遍前缀和快速计数。

但是猫树的空间很爆炸，所以考虑 **离线** 处理猫树的整个操作。

那么最后我们就 $O((n \log n + q) \times k^2)$ 的做完了。

```cpp
#include<bits/stdc++.h>
#define int long long
const int mod = 1e9+7;
using namespace std;
const int maxn = 2e5+114;
int pre[50001][21];
int ans[maxn],a[maxn],lm[21][21],rm[21][21];
struct query{
	int l,r,id;
};
void solve(int l,int r,queue<query> &s){
	if(s.size()==0||l>r) return ;
	if(l==r){
		while(s.size()>0){
			ans[s.front().id]=1;
			s.pop();
		}
		return ;
	}
	int mid=(l+r)/2;
	queue<query> L,R,M;
	while(s.size()>0){
		int lt=s.front().l,rt=s.front().r;
		if(rt<=mid){
			L.push(s.front());
		}
		else if(lt>mid){
			R.push(s.front());
		}
		else{
			M.push(s.front());
		}
		s.pop();
	}
	solve(l,mid,L);
	solve(mid+1,r,R);
	for(int i=l;i<=r;i++)
		for(int j=1;j<=20;j++)
			for(int k=1;k<=20;k++) pre[i][j]=0,lm[j][k]=0,rm[j][k]=0;
	for(int i=mid;i>=l;i--){
		for(int j=a[i];j<=20;j++){
			for(int k=1;k<=20;k++){
				lm[a[i]][k]+=lm[j][k];
				lm[a[i]][k]%=mod; 				
			}
		}
		lm[a[i]][a[i]]++;
		lm[a[i]][a[i]]%=mod;
		for(int j=1;j<=20;j++){
			for(int k=j;k<=20;k++){
				pre[i][k]+=lm[j][k];
				pre[i][k]%=mod;
			}
		}
	}
	for(int i=mid+1;i<=r;i++){
		for(int j=1;j<=20;j++){
			for(int k=a[i];k>=1;k--){
				rm[j][a[i]]+=rm[j][k];
				rm[j][a[i]]%=mod;
			}
		}
		rm[a[i]][a[i]]++;
		rm[a[i]][a[i]]%=mod;
		for(int j=1;j<=20;j++){
			for(int k=j;k<=20;k++){
				pre[i][j]+=rm[j][k];
				pre[i][j]%=mod;
			}
		}
	}
	while(M.size()>0){
		int lt=M.front().l,rt=M.front().r;
		for(int i=1;i<=20;i++){
			for(int j=i;j<=20;j++){
				ans[M.front().id]+=(pre[lt][i]*pre[rt][j])%mod;
				ans[M.front().id]%=mod;
			}
		}
		for(int i=1;i<=20;i++){
			ans[M.front().id]+=(pre[lt][i]+pre[rt][i])%mod;
			ans[M.front().id]%=mod;
		}
		M.pop();
	}
}
int n,m,K;
queue<query> S;
signed main(){
ios::sync_with_stdio(0);
cin.tie(0);
cout.tie(0);
cin>>n>>K;
for(int i=1;i<=n;i++) cin>>a[i];
cin>>m;
for(int i=1;i<=m;i++){
	query Q;
	cin>>Q.l>>Q.r;
	Q.id=i;
	S.push(Q);
}
solve(1,n,S);
for(int i=1;i<=m;i++){
	cout<<(ans[i]+1)%mod<<'\n';
}
return 0;
}

```
