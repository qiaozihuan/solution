题意：

给定一个排列，随机进行 $K$ 次交换操作，问最后排列有序的概率。

考虑经典结论是交换本质是在合并/分裂两个置换环。

而有序的本质是置换环数量为 $n$。

我们考虑把他刻画为与排列无关的计数问题。

考虑到环之间不存在顺序，只关心环的大小，个数，也不关心环中的标号。

也就是说一个环用大小即可刻画！

暴力搜索出可能置换环形态，会发现只有 $6000$ 种左右。

考虑 dp，我们要知道一个状态进行如何操作方式，会到怎样的形态。

如果操作是合并，转移权值是两个环大小的乘积。

而操作如果是分裂，枚举一个环的大小，就可以得知了。

将这些转移描述成三元组 $(u,v,w)$。

记 $dp_{i,S}$ 为目前做了 $i$ 次操作，状态为 $S$ 的方案。

那么每次的转移就可以写成 $dp_{i,u}\times \to dp_{i,v}$。

从置换环为 $n$ 的方案倒序转移就可以得到答案。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=1e9+7;
int n,k,t,tot,gtot;
int book[35],tmp[35];
int c[6005][35];
array<int,3> dpz[400006];
map<long long,int>mp;
int gethash(){
	long long ans=0;
	for(int i=1;i<=n;i++){
		ans=(ans*41+book[i]+1)%(int)(1e9+7);
	}
	ans%=(int)(1e9+7);
	return ans;
}
void dfs(int u,int sum){
//	cout<<"go "<<u<<" "<<sum<<'\n';
	if(u==n+1&&sum==n){
//		cout<<"have a result"<<tot<<'\n';
//		for(int i=1;i<=n;i++)cout<<book[i]<<" ";

///		cout<<"\n";
		++tot;
	//cout<<gethash()<<" ";
		for(int i=1;i<=n;i++)c[tot][i]=book[i];
		mp[gethash()]=tot;
		return ;
	}
	if(u==n+1)return;
	for(int i=0;i*u+sum<=n;i++){
		book[u]=i;
		dfs(u+1,i*u+sum);
	}
}
void init(){
	dfs(1,0);
//	cout<<"\n";
//	cout<<"manbo\n";
	for(int i=1;i<=tot;i++){
//		cout<<"now:"<<i<<"\n";
		for(int j=1;j<=n;j++)book[j]=c[i][j];
		for(int j=1;j<=n;j++){
			for(int k=j;k<=n;k++){
				if(j==k){
					if(book[j]>1){
						book[j]-=2;
						//cout<<"j:"<<j<<"\n";
//						for(int l=1;l<=n;l++)cout<<book[l]<<" ";
//						cout<<"\n";
						book[2*j]++;
						array<int,3>res;
						res[0]=i;
						res[1]=mp[gethash()];
						res[2]=j*j*(book[j]+2)*(book[j]+1)/2;
						book[j]+=2;
						dpz[++gtot]=res;
						book[2*j]--;
					}
				}else{
					if(book[j]==0||book[k]==0)continue;
//					cout<<j<<" "<<k<<"\n";
					array<int,3>res;
					res[2]=j*k*book[k]*book[j];
					book[j]--;book[k]--;
					book[j+k]++;
					res[0]=i;
					res[1]=mp[gethash()];
					dpz[++gtot]=res;
					book[j]++;book[k]++;book[j+k]--;
				}
			}
			if(book[j]>=1){
				for(int k=1;k<=j/2;k++){
					++gtot;
					dpz[gtot][0]=i;
					if((j&1)||(k!=j/2))dpz[gtot][2]=book[j]*j;
					else dpz[gtot][2]=book[j]*j/2;		
					book[j]--;
					book[k]++;
					book[j-k]++;
					dpz[gtot][1]=mp[gethash()];
					book[j]++;
					book[k]--;
					book[j-k]--;
				}
			}
		}
	}
//	cout<<"hereis\n";
//	for(int i=1;i<=gtot;i++){
//		cout<<dpz[i][0]<<" "<<dpz[i][1]<<" "<<dpz[i][2]<<"\n";
//	}
}
int f[2][6005],ansid,a[35];
int id[100005];
bool vis[35];
void solve(int x){
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=1;i<=n;i++)vis[i]=book[i]=0;
	for(int i=1;i<=n;i++){
		if(vis[i])continue;
		int u=a[i],cnt=1;
		while(u!=i){
			vis[u]=1;
			cnt++;
			u=a[u];
		}
//		cout<<"have "<<cnt<<'\n';
		book[cnt]++;
	}
	id[x]=mp[gethash()];

}
int main(){
	// freopen("flag.in","r",stdin);
	// freopen("flag.out","w",stdout);
	cin>>n>>k>>t;
	init();
//	ansid=mp[gethash()];
	for(int i=1;i<=t;i++){
		solve(i);
	}
	bool T=0;
	f[0][tot]=1;
	for(int i=1;i<=k;i++){
		memset(f[T^1],0,sizeof(f[T^1]));
		for(int j=1;j<=gtot;j++){
			f[T^1][dpz[j][0]]=(f[T^1][dpz[j][0]]+1ll*f[T][dpz[j][1]]*(dpz[j][2])%mod)%mod;
		}T^=1;
	}
	for(int i=1;i<=t;i++)cout<<f[T][id[i]]<<'\n';
}

```
