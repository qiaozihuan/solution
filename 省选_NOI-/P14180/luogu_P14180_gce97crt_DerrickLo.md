两个序列排序后不相等显然无解。先考虑 $n>3$ 的情况，我们将这个操作弱化为将一个数插入前或后相差 $>1$ 的位置，也就是不能交换相邻的数，那么从前往后扫，若 $a_i\neq b_i$ 则找到最大的 $j$ 满足 $a_j=b_i$，若 $j\neq i+1$ 则可以直接向前插，如果 $j=i+1$ 则我们将 $a_i$ 插到最后面。第二种操作会在 $i=n-1$ 时无法操作，那么我们先将第 $n-1$ 个数插到最前面，再将其插到最后面即可。对于 $n\le 3$ 的情况不难特判。使用平衡树优化这个过程，时间复杂度 $\mathcal O(n\log n)$。

以下是一份 $\mathcal O(n^2)$ 的代码，在现时限 500ms 下仍能通过。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int t,op,n,m,a[50005],b[50005],cnt1[50005],cnt2[50005];
struct nd{int x,y,z;};
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>t>>op;
	while(t--){
		cin>>n>>m;
		for(int i=1;i<=n;i++)cin>>a[i];
		for(int i=1;i<=m;i++)cin>>b[i];
		if(n!=m){cout<<"-1\n";continue;}
		int flag=1;
		for(int i=1;i<=n;i++)cnt1[a[i]]++,cnt2[b[i]]++;
		for(int i=1;i<=n;i++)flag&=cnt1[a[i]]==cnt2[a[i]];
		for(int i=1;i<=n;i++)cnt1[a[i]]--,cnt2[b[i]]--;
		if(!flag){cout<<"-1\n";continue;}
		if(n==3){
			for(int i=1;i<=n;i++)a[n+i]=a[i];
			int pos=0;
			for(int i=1;i<=n;i++){
				int flag=1;
				for(int j=i;j<i+n;j++)flag&=a[j]==b[j-i+1];
				if(flag){pos=i;break;}
			}
			if(!pos){cout<<"-1\n";continue;}
			if(pos==1){cout<<"0\n";continue;}
			if(pos==2){cout<<"1\n2 3 0\n";continue;}
			cout<<"1\n1 2 1\n";continue;
		}
		vector<nd>v;
		for(int i=1;i<=n;i++)if(a[i]!=b[i]){
			int pos=0;
			for(int j=n;j>i;j--)if(a[j]==b[i]){pos=j;break;}
			if(pos==i+1){
				if(i==n-1){
					v.push_back({1,i-1,1});
					v.push_back({2,n,0});break;
				}
				int x=a[i];v.push_back({i+1,n,i-1});
				for(int j=i;j<n;j++)a[j]=a[j+1];a[n]=x;
			}
			else{
				v.push_back({i,pos-1,i});
				for(int j=pos;j>i;j--)a[j]=a[j-1];a[i]=b[i];
			}
		}
		cout<<v.size()<<"\n";
		for(auto x:v)cout<<x.x<<" "<<x.y<<" "<<x.z<<"\n";
	}
}
```
