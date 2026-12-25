# 思路

正难则反，我们可以先求合法的情况有多少种，再用总数减去即可得到不合法的情况有多少种。

使用树形 DP。设 $dp_x[a,b,c,d]$ 表示节点 $x$ 的父亲、祖父、曾祖父、高祖父分别为 $a,b,c,d$ 时，节点 $x$ 的子树内所有节点的合法填数方案。注意，状态中没有记录节点 $x$ 上填的数，这个会在状态转移时枚举求和。

在处理节点 $x$ 时，先递归处理它的所有子节点 $y$。假设节点 $x$ 上填的数为 $e$，它的四级祖先上填的数分别为 $a,b,c,d$，那么子节点 $y$ 的四级祖先上填的数就分别为 $e,a,b,c$。设 $S_x$ 表示节点 $x$ 的子节点集合，那么在不考虑限制时，有
$$dp_x[a,b,c,d]=\sum_{e=0}^9\prod_{y\in S_x}dp_y[e,a,b,c]$$
发现 $dp_y[e,a,b,c]$ 与 $d$ 无关，因此我们可以先计算出所有的 $dp_y$，再计算 $dp_x$，避免重复计算。具体地，设
$$pr_x[e,a,b,c]=\prod_{y\in S_x} dp_y[e,a,b,c]$$
并规定 $S_x=\varnothing$ 时 $pr_x$ 中的所有值均为 $1$。设
$$sum_x=\sum_{e=0}^9 pr_x[e,a,b,c]$$
那么在加入限制时，设节点 $x$ 上的限制集合为 $L_x$，则
$$dp_x[a,b,c,d]=sum_x-\sum_{(e,a,b,c,d)\in L_x}\prod_{y\in S_x}dp_y[e,a,b,c]\\=sum_x-\sum_{(e,a,b,c,d)\in L_x}pr_x[e,a,b,c]$$
根据题面中的输入格式可知根节点的编号是 $0$，因此最终答案即为
$$(10^n-dp_0[0,0,0,0])\bmod 1234567$$

时间复杂度为 $O(N\cdot 10^4+M)$，在运用一些卡常技巧后便可顺利通过此题（具体可以参看代码中的注释）。

# 代码

::::success[AC]
```cpp
#include<bits/stdc++.h>
using namespace std;
using pii=pair<int,int>;
using ll=long long;
const int N=2e4+10;
const int dp_sz=1e4,p=1234567;

int n,m;
vector<int> g[N];
vector<int> lim[N];

int ans;

int GetId(int a,int b,int c,int d){
    return a*1000+b*100+c*10+d;
}

// 卡常技巧 1：将所有状态全部存储下来会 MLE，因此在树形 DP 过程中传递 dp 数组。
vector<int> Dfs(int x){
    vector<int> pr;
    bool f=0;
    for(auto& y:g[x]){
        vector<int> dp_y=Dfs(y);
        // 卡常技巧 2：适当处理子节点的 dp 数组，对于第一个子节点的直接使用移动语义，对于后面的子节点才累乘。若无子节点则全部赋值为 1。
        if(!f){
            pr=move(dp_y);
            f=1;
        }else{
            for(int i=0;i<dp_sz;++i){
                pr[i]=(ll)pr[i]*dp_y[i]%p;
            }
        }
    }
    if(!f) pr.assign(dp_sz,1);
    vector<int> dp_x(dp_sz,0);
    for(int a=0;a<=9;++a){
        for(int b=0;b<=9;++b){
            for(int c=0;c<=9;++c){
                int s=0;
                // 卡常技巧 3：经检验，这里的累加不会溢出，因此只在最后取模一次，减少大量模运算。
                for(int e=0;e<=9;++e) s+=pr[GetId(e,a,b,c)];
                s%=p;
                for(int d=0;d<=9;++d) dp_x[GetId(a,b,c,d)]=s;
            }
        }
    }
    for(auto l:lim[x]){
        int c[5];
        for(int i=4;i>=0;--i){
            c[i]=l%10;
            l/=10;
        }
        int i=GetId(c[1],c[2],c[3],c[4]),j=GetId(c[0],c[1],c[2],c[3]);
        dp_x[i]=(dp_x[i]-pr[j])%p;
    }
    return dp_x;
}

void Solve(){
    // 注意要对限制去重，不然会使答案偏小。
    for(int i=0;i<n;++i){
        sort(lim[i].begin(),lim[i].end());
        lim[i].erase(unique(lim[i].begin(),lim[i].end()),lim[i].end());
    }
    int tot=1,cnt=Dfs(0)[0];
    for(int i=0;i<n;++i) tot=tot*10%p;
    ans=((tot-cnt)%p+p)%p;
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	
	cin>>n>>m;
	for(int i=1;i<n;++i){
        int fa; cin>>fa;
        g[fa].push_back(i);
    }
    for(int i=1;i<=m;++i){
        int x,l; cin>>x>>l;
        lim[x].push_back(l);
    }
    
    Solve();
    
    cout<<ans<<"\n";

	return 0;
}

```

::::
