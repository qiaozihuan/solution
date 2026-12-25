## 题目分析

首先看一眼应该能猜出来应该把最长的段放在中间，然后剩下的段从长到短左右交替放，问题变为计算题（如果你看样例没发现也可以打个暴力看看就知道了）。

考虑快速处理这个计算问题，后面 $a_i$ 表示这一段的数的个数。有一个暴力计算的方法就是给每个数来说对以其为右端点的区间统计。式子是 $a_i\times(sum_{i-1}+\sum\limits_{j=1}^{i-1}sum_{j}\times(i-j))$。

注意到和为 $n$ 的不同的数有 $O(\sqrt n)$ 个，考虑相同的数合并成一个段一起算贡献，维护 $sum$ 和后面那个求和式的值就可以 $O(\sqrt n)$ 回答一次静态问题。

修改考虑莫队优化，每次修改 $a$ 的权值数组 $cnt$，用链表维护有效的值即可做到 $O(n\sqrt{q}+q\sqrt{n})$，前者是移动指针，后者是刚才的查询。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=3e5+2,Q=5e4+1,B=N/sqrt(Q),Inf=0x3f3f3f3f3f3f3f3f;
int n,q,a[N],b[N],cnta[N],cnt[N],pre[N],nxt[N],ans[Q];
vector<array<int,2> >vec;
vector<array<int,3> >queries;
void init(){
    cnt[0]=Inf,nxt[0]=N-1,pre[N-1]=0;
    return;
}
void add(int x,int perv,int nxet){
    nxt[perv]=x,pre[x]=perv,pre[nxet]=x,nxt[x]=nxet;
    return;
}
void erase(int x){
    nxt[pre[x]]=nxt[x],pre[nxt[x]]=pre[x],pre[x]=nxt[x]=0;
    return;
}
void addv(int x){
    if(!(cnt[cnta[x]+1]++))
        add(cnta[x]+1,cnta[x],nxt[cnta[x]]);
    if((cnt[cnta[x]]--)==1)
        erase(cnta[x]);
    cnta[x]++;
    return;
}
void erasev(int x){
    if(!(cnt[cnta[x]-1]++))
        add(cnta[x]-1,pre[cnta[x]],cnta[x]);
    if((cnt[cnta[x]]--)==1)
        erase(cnta[x]);
    cnta[x]--;
    return;
}
void precalc(){
    static deque<array<int,2> >dq;
    int isod=0;
    dq.clear(),vec.clear();
    if(pre[N-1]){
        dq.push_back({pre[N-1],cnt[pre[N-1]]});
        isod=(cnt[pre[N-1]]&1);
    }
    for(int i=pre[pre[N-1]];i;i=pre[i]){
        if(isod)
            dq.push_front({i,(cnt[i]+1)/2}),dq.push_back({i,cnt[i]/2});
        else
            dq.push_back({i,(cnt[i]+1)/2}),dq.push_front({i,cnt[i]/2});
        isod^=(cnt[i]&1);
    }
    for(auto[a,b]:dq)
        vec.push_back({a,b});
    return;
}
int calc(){
    int pre=0,sum=0,ret=0;
    precalc();
    for(auto[val,k]:vec){
        ret+=k*(val*(val+1)/2)+val*(k*sum+(k*(k+1)/2)*pre+val*b[k]);
        sum+=k*pre+(k*(k+1)/2)*val,pre+=k*val;
    }
    return ret;
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    cin>>n>>q;
    for(int i=1;i<=n;i++)
        cin>>a[i];
    for(int i=1;i<=n;i++)
        b[i]=b[i-1]+((i-1)*(i+2)/2);
    for(int i=1,l,r;i<=q;i++){
        cin>>l>>r;
        queries.push_back({i,l,r});
    }
    sort(queries.begin(),queries.end(),[](array<int,3>x,array<int,3>y)->bool{
        auto[idx,lx,rx]=x;
        auto[idy,ly,ry]=y;
        if(lx/B!=ly/B)
            return lx<ly;
        else if((lx/B)&1)
            return rx>ry;
        else
            return rx<ry;
    });
    init();
    for(int curl=1,curr=0;auto[id,l,r]:queries){
        while(curr<r)
            addv(a[++curr]);
        while(l<curl)
            addv(a[--curl]);
        while(r<curr)
            erasev(a[curr--]);
        while(curl<l)
            erasev(a[curl++]);
        ans[id]=calc();
    }
    for(int i=1;i<=q;i++)
        println("{}",ans[i]);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
