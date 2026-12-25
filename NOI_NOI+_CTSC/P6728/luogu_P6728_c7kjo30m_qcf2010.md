# 思路

最简单的想法就是搜索出所有子序列，排序后计算前 $k$ 个的哈希值。但是 $2^n-1$ 太大，不可行。注意到 $k$ 较小，因此我们按照字典序搜索出前 $k$ 个子序列即可。

如何枚举呢？最简单的想法是，对于当前搜索到的子序列，找到其后最小的数，扩展为新的子序列，继续搜索，直至搜到 $k$ 个为止。

但这个想法有个问题：多个子序列的值可能相同。以样例 2 为例，$a=[1,3,1]$，子序列 $[1]$ 既有可能是 $a_1$，也有可能是 $a_3$。如果按照上述方法扩展，既不知道有几个值相同的子序列，也不知道这些值相同的子序列的最后一个元素的位置分别是多少。

于是我们可以在搜索时记录当前子序列的结尾位置集合 $e$ 并保证其升序。这样就可以在一次搜索内解决所有值相同的所有子序列。方便起见，以序列为 $[1,2,1,2]$ 为例讲解如何搜索与扩展。

搜索时需要记录当前子序列的哈希值 $h$ 与结尾位置集合 $e$。假设搜索到了子序列 $[2]$，则 $e=\{2,4\}$。因为 $e$ 升序，所以 $e_1$ 一定是最小的，因此所有在 $e_1$ 后面的元素都可能成为扩展的元素。因为需要字典序最小，所以先找到 $e_1$ 后最小的元素 $x=1$ 扩展为新子序列的结尾，计算新的哈希值 $h'=(Bh+x)\bmod M$，然后统计新的子序列的结尾位置集合 $e'$。新的子序列的结尾元素 $x=1$，位置 $p=3$，因此我们需要找到 $e$ 中有多少个元素 $<p$。$e$ 中有 $1$ 个元素 $<3$，所以向 $e'$ 中加入 $1$ 个 $3$。现在得到了新的子序列，并且共有 $|e'|$ 个，所以在总输出次数不超过 $K$ 时，输出 $|e'|$ 个 $h'$，然后继续搜索。回溯后寻找 $e_1$ 后第二小的元素 $x=2$，计算 $h'$，统计 $e'$，然后继续搜索，回溯后寻找 $e_1$ 后第三小的元素，发现不存在，退出本次搜索。

现在我们需要解决的一个问题是如何快速得知 $e_1$ 后第若干小的元素。在 $e_1$ 之后就等价于该元素最后一次出现的位置要比 $e_1$ 大，第若干小就等价于该元素比之前找到的元素要大。那我们可以以元素的值域为区间，建一张 ST 表维护元素最后一次出现的位置的最大值。设元素最大值为 $m$，我们只需要二分元素大小 $x$，每次查询 $[x,m]$ 是否 $>e_1$ 即可。

上面说的还是比较模糊，具体还是参考代码。反复阅读后，就会发现这个做法实在是“只可意会不可言传”。

# 代码

::::success[AC]
```cpp
#include<bits/extc++.h>
using ll=long long;
using namespace std;
const int N=1e5+10,L=20;
const int max_v=1e5;

int n,k;
ll b,m;

vector<int> pos[N];
int lst_pos[N];
int l2[N],st[N][L];
int ans_cnt;

void Build(){
    for(int i=2;i<=max_v;++i) l2[i]=l2[i/2]+1;
    for(int i=1;i<=max_v;++i) st[i][0]=lst_pos[i];
    for(int j=1;j<=l2[max_v];++j){
        for(int i=1;i+(1<<j)-1<=max_v;++i){
            st[i][j]=max(st[i][j-1],st[i+(1<<(j-1))][j-1]);
        }
    }
}

int Query(int l,int r){
    int len=l2[r-l+1];
    return max(st[l][len],st[r-(1<<len)+1][len]);
}

int Find(int lim,int x){
    int l=lim,r=max_v;
    while(l<r){
        int mid=(l+r)/2;
        if(Query(lim,mid)>x) r=mid;
        else l=mid+1;
    }
    if(lim<=max_v&&Query(lim,l)>x) return l;
    return 0;
}

void Dfs(ll h,const vector<int>& end_pos){
    if(ans_cnt>=k) return;
    int min_pos=end_pos.front(),st_v=1;
    while(ans_cnt<k){
        int v=Find(st_v,min_pos);
        if(!v) break;
        ll new_h=(h*b+v)%m;
        vector<int> new_end_pos;
        int st_i=upper_bound(pos[v].begin(),pos[v].end(),min_pos)-pos[v].begin();
        for(int i=st_i;i<pos[v].size()&&new_end_pos.size()<k;++i){
            int p=pos[v][i];
            int cnt=lower_bound(end_pos.begin(),end_pos.end(),p)-end_pos.begin();
            while(cnt--&&new_end_pos.size()<k) new_end_pos.push_back(p);
        }
        for(int i=0;i<new_end_pos.size()&&ans_cnt<k;++i,++ans_cnt) cout<<new_h<<"\n";
        Dfs(new_h,new_end_pos);
        st_v=v+1;
    }
}

void Solve(){
    Build();
    Dfs(0,{-1});
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    for(int i=1;i<=max_v;++i) lst_pos[i]=-1;

    cin>>n>>k>>b>>m;
    for(int i=1;i<=n;++i){
        int x; cin>>x;
        pos[x].push_back(i);
        lst_pos[x]=i;
    }

    Solve();
    
    return 0;
}
```
::::
