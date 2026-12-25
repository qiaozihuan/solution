## P6325 [COCI 2006/2007 #4]  ISPITI 题解

提供一篇易懂的 cdq 分治题解。

---

### 题意：
有 $n$ 个操作，操作一是新增一个元素 $(a,b)$，操作二是询问对于一个元素 $i$，在所有 $a \ge a_i$ 且 $b \ge b_i$ 的元素里 $b$ 最小的元素编号，若 $b$ 相同则输出 $a$ 最小的，保证没有两个元素完全相同，并且不能选择自己。

---

### 思路：
这是一个明显的三维偏序问题，考虑离线用 cdq 做，以时间为第一维，这使得只有前面出现的点能对后面的询问产生贡献。在分治过程中将数组按照 $a_i$ 从大到小排序，用一个 set 维护符合要求的点，对于每一个在 $mid$ 之后的询问，到 set 里去找一个最接近的满足要求的点即可。

---
### 细节：
1. 在 set 中找点时有可能找到自己，需找到除自己以外的最优点。
2. 每一次处理完跨区间的贡献后要在 set 里删除掉这一步的更改。
---

### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,idx,qdx;
const int N = 2e5+10,inf=2e9+10;
struct node{
    int typ,a,b,id,qid;
}a[N];
pair<int,int> stu[N];
struct Ans{
    int b,a,id;
    friend bool operator <(Ans x,Ans y){
        if(x.b==y.b){return x.a<y.a;}
        else return x.b<y.b;
    }
}ans[N];
set<Ans> s;
bool cmp(int x,int y){
    return a[x].a>a[y].a;
}
void cdq(int l,int r){
    if(l>=r)return;
    int mid=(l+r)/2;
    cdq(l,mid);cdq(mid+1,r);
    vector<int> p,q;
    for(int i=l;i<=mid;i++){
        if(a[i].typ==0){
            p.push_back(i);
        }
    }
    for(int i=mid+1;i<=r;i++){
        if(a[i].typ==1){
            q.push_back(i);
        }
    }
    sort(p.begin(),p.end(),cmp);
    sort(q.begin(),q.end(),cmp);
    int i=0;
    for(auto j:q){
        while(i<p.size()&&a[p[i]].a>=a[j].a){
            s.insert({a[p[i]].b,a[p[i]].a,a[p[i]].id});
            i++;
        }
        int cnt=0;
        auto it=s.lower_bound({a[j].b,-1,-1});
        while(it!=s.end()&&cnt<2){
            Ans c = *it;
            if(a[j].id!=c.id){
                if(c<ans[a[j].qid]){
                    ans[a[j].qid]=c; 
                }
                break;
            }
            cnt++;
            it++;
        }
    }
    for(int k=0;k<i;k++){
        s.erase({a[p[k]].b,a[p[k]].a,a[p[k]].id});
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        char op;
        int u,v;
        cin>>op;
        if(op=='D'){
            cin>>u>>v;
            stu[++idx]={u,v};
            a[i]={0,u,v,idx,-1};
        }else{
            cin>>u;
            a[i]={1,stu[u].first,stu[u].second,u,++qdx};
        }
    }
    for(int i=1;i<=qdx;i++){
        ans[i]={inf,inf,-1};
    }
    cdq(1,n);
    for(int i=1;i<=qdx;i++){
        if(ans[i].id==-1){
            cout<<"NE"<<endl;
        }else{
            cout<<ans[i].id<<endl;
        }
    }
    return 0;
}
```
