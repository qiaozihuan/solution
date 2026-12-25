一个比较好想的 $O(n^2)$ 做法。

先特判序列已经有序。枚举第一次操作。

定义事件 $Q(x)$ 表示将 $\le x$ 的看为 $0$，其他看为 $1$，整个序列有序。对所有事件的完成时间进行 $\min - \max$ 容斥。

把已经有序的事件扔掉。剩下的事件，修改后的序列一开始形如 `00011110011`。设两段 $1$ 个数分别为 $x,y$。显然所有事件的 $x$ 按升序排序后 $y$ 也升序。

注意到如果 $x_1\le x_2\le x_3, y_1 \le y_2 \le y_3$，那么 $(x_2,y_2)$ 对应的那个事件一定完成地不早于 $(x_1,y_1),(x_3,y_3)$ 中较早的那个。这个结论实际上等价于，如果序列中前 $i$ 个数由 $1 \sim i$ 构成，那么要么 $\forall x<i$，前 $x$ 个数由 $1 \sim x$ 构成，要么 $\forall x>i$，前 $x$ 个数由 $1 \sim x$ 构成。因为我们已经进行了一次操作，那么无论如何操作，序列一定能划分为两个递增子串。进而容易证明该结论。

于是只需要考虑容斥集合 $S$ 为『单个事件』，和『$x$ 排序后相邻两个事件』（其他的通过容斥系数全部消掉）。考虑怎么求两个事件的 $\mathbb{E}[\min(T_1,T_2)]$。对于两个相邻事件，这两个事件中，假如是 `0001110111` 和 `0011110111` 这种（即多的 $1$ 在第一段），那么后一个完成地一定不早于第前一个，所以 $\mathbb{E}[\min(T_1,T_2)]=\mathbb{E}[T_1]$。对于另一种，即 `0001110011` 和 `0001110111` 这种，则恰好相反，较早的是后一个。于是我们就把两个事件的较早完成时间期望转化为一个事件的完成时间期望。

对于一个事件，求它排序的期望时间，只需记录第一段 $1$ 个数和第二段 $0$ 个数即可转移。DP 可以共用，只用算一次。

使用前缀和优化 DP。总时间复杂度 $O(n^2)$。

:::info[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;

#include"fpmodint.hpp"
using Z=fpx::mod998244353;

const int N=10005;
int lstn;
int n,a[N],at[N];
Z ans,inv[N];
vector<pair<int,int>>req;
vector<vector<Z>>f;
Z sp[N];

Z ww(int x,int y,int p){
	return f[x][n-p-y];
}

Z sol(int p){
	//at[i]=1:值i在左侧，=0:值i在右侧
	req.clear();
	int l=0,r=0;
	for(int i=n;i>=1;i--){
		if(at[i]==1)l++;
		else r++;
		if(l&&r<n-p){
			req.emplace_back(l,r);
		}
	}
	if(req.empty())return 0;

	Z ans=0;
	
	for(int i=0;i+1<req.size();i++){
		int x1=req[i].first,y1=req[i].second;
		int x2=req[i+1].first,y2=req[i+1].second;
		if(x2==x1+1)ans-=ww(x1,y1,p);
		else ans-=ww(x2,y2,p);
	}
	for(int i=0;i<req.size();i++){
		int x=req[i].first,y=req[i].second;
		ans+=ww(x,y,p);
	}
	
	return ans;
}

void initdp(int n){
    if(n==lstn)return;
    memset(sp,0,sizeof(sp));
    f.assign(n+1,{});
    for(int i=1;i<=n;i++){
        f[i].resize(n-i+1);
        Z sm=0;
        for(int j=1;i+j<=n;j++){
            Z&vl=f[i][j];
            vl=n;
            // for(int k=1;k<i;k++)vl+=f[k][j];
            // for(int k=1;k<j;k++)vl+=f[i][k];
            vl+=sp[j];
            vl+=sm;
            vl*=inv[n-1];
            sm+=f[i][j];
            sp[j]+=f[i][j];
        }
    }
    lstn=n;
}

void solve(){
	cin>>n;for(int i=1;i<=n;i++)cin>>a[i];
	if(is_sorted(a+1,a+n+1)){
		cout<<0<<endl;
		return;
	}
	ans=0;
	initdp(n);
	for(int i=1;i<=n;i++)at[i]=0;
	for(int i=1;i<=n;i++){
		at[a[i]]=1;
		ans+=(1+sol(i))*inv[n];
	}
	cout<<ans<<endl;
}

int main(){
	for(int i=1;i<N;i++)inv[i]=(Z)1/i;
	int T;cin>>T;while(T--)solve();
	cerr<<1000.*clock()/CLOCKS_PER_SEC<<"ms"<<endl;
} 
```

:::
