# [P11191](https://www.luogu.com.cn/problem/P11191)        
感觉是后三道最简单的一道。         

离线询问，然后从小往大扫 r，每个点维护一个值 $v_i$ 表示 $l\le v_i$ 是点 $i$ 的剧团能在 $[l,r]$ 的操作中退场的充要条件，如果无论如何都不能退场，$v$ 是 0。维护完 $v$，使用一个树状数组就可以查询答案。        

考虑如何维护这个值，当 $r$ 右移时，只有 $v_{a_r}$ 会发生变化，其取值显然会变化为 $\min(r,\max_{u\in e(a_r)} v_u)$，如果直接遍历后继，会被菊花卡掉，但是还有一种做法是在修改 $v_i$ 的时候同时修改其前驱。两种做法拼到一起就有了一个 $O(k\sqrt{m\log m}+q\log k+m\log m)$ 的做法。       

考虑对于出度小于 $B$ 的，暴力遍历后继取 $\max$，复杂度 $O(B)$。出度大于 $B$ 的点只有 $\frac{m}{B}$ 个，令这些点为特殊点，对于这些点维护一个优先队列，存放其后继的 $v$。在修改一个点的 $v$ 的时候，遍历其所有特殊点祖先，更新优先队列，复杂度 $O(\frac{m}{B}\log m)$，取 $B=\sqrt{m\log m}$ 即可。             

代码：          


```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,k,q,a[500003],v[500003],B=1000,k1,k2,k3,k4,k5,k6,k7,k8,k9,ql[500003],qr[500003],ans[500003];
int head[500003],cd[500003],nxt[500003],ed[500003];
int head2[500003],ed2[500003],nxt2[500003],tot;
vector<int>qlst[500003];
priority_queue<pair<int,int> >Q[200003];
int TreeAr[500003];
int lowbit(int X){return (X&(-X));}
void modify(int wz,int v){
    wz++;
    for(int i=wz;i<=k+2;i+=lowbit(i))TreeAr[i]+=v;
    return;
}
int Query(int l,int r){
    l++;r++;
    int ret=0;
    for(int i=r;i;i-=lowbit(i))ret+=TreeAr[i];
    for(int i=l-1;i>0;i-=lowbit(i))ret-=TreeAr[i];
    return ret;
}
void upd(int X,int nowv){
    modify(v[X],-1);
    v[X]=0;
    if(cd[X]<=B){
        for(int j=head[X];j;j=nxt[j]){
            v[X]=max(v[X],v[ed[j]]);
        }
    }
    else{
        while(Q[X].top().first!=v[Q[X].top().second])Q[X].pop();
        v[X]=Q[X].top().first;
    }
    v[X]=min(v[X],nowv);
    for(int i=head2[X];i;i=nxt2[i])Q[ed2[i]].push(make_pair(v[X],X));
    modify(v[X],1); 
    return;
}
int main(){
    ios::sync_with_stdio(false);
    cin>>k1>>n>>m>>k>>q;
    for(int i=1;i<=m;i++){
        cin>>k1>>k2;
        ed[i]=k2;
        nxt[i]=head[k1];
        head[k1]=i;
        cd[k1]++;
    }
    for(int i=1;i<=k;i++)cin>>a[i];
    for(int i=1;i<=q;i++)cin>>ql[i]>>qr[i];
    for(int i=1;i<=q;i++)qlst[qr[i]].emplace_back(i);
    for(int i=2;i<=n;i++)v[i]=0;
    v[1]=k+1;
    for(int i=1;i<=n;i++){
        modify(v[i],1);
        if(cd[i]>B){
            for(int j=head[i];j;j=nxt[j])Q[i].push(make_pair(v[ed[j]],ed[j]));
            for(int j=head[i];j;j=nxt[j]){
                ed2[++tot]=i;
                nxt2[tot]=head2[ed[j]];
                head2[ed[j]]=tot;
            }
        }
    }
    for(int i=1;i<=k;i++){
        upd(a[i],i);
        for(auto j:qlst[i])ans[j]=(n-1)-Query(ql[j],qr[j]);
    }
    for(int i=1;i<=q;i++)cout<<ans[i]<<'\n';
    return 0;   
}
```
