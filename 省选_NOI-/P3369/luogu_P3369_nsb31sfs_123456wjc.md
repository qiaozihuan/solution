### 题意简析

实现一个支持增删，查前驱后继，查排名、第 $k$ 大的数据结构。

### 做法介绍

本题的平衡树实现很常见了。但对于没那么擅长使用平衡树（比如我）的人，我们还有其他类似的数据结构可以用，比如接下来要介绍的跳表。

跳表，顾名思义就是用远近不同的一组指针优化链表的方法。在正常链表的基础上，我们增加 $\log N$ 层链表，每一层链表的步长相较下一层要翻一倍。这样，从最顶端的链表开始，能走就走，不能走就前往下一层。这样跳转，只需要走 $O(\log N)$ 次指针。

然而，对于链表的增删改查，上面的精细结构显然实现不了。因此，在插入一个节点时随机决定它的最大层数，就可以在期望意义上实现刚才这一套理论。具体地，我们重复迭代，每次以 $p$ 的概率提升节点的层级，直到提升结束。在一般的实现中，取 $p=0.5$。为了方便理解，我们有下面的伪代码：

```cpp
int randlevel(){
    int level=1;
    while(rand()%2) level++;
    return level;
}
```

然后，节点的 $k$ 层指针就指向下一个最大层数 $\ge k$ 的节点。

不过对于本题而言，还需要 $\text{span}$ 域来支持各种排名类的操作。需要给每个指针额外维护指针跳过的节点数目。

### 示例代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int Inf=0x3f3f3f3f;
const int L=22;
struct Skiplist{
    struct node{
        int key;
        vector<int> nxt;
        vector<int> span;
        node(int x,int n):key(x),nxt(n),span(n,1){}
    };
    vector<node> lst;
    vector<int> erased;
    pair<int,int> upd[L];
    Skiplist(){
        lst.emplace_back(Inf,0);
        lst.emplace_back(-Inf,L);
    }
    int randlevel(){
        return min(L,__builtin_ctz(rand()+1)+1);
    }
    int newnode(){
        if(!erased.empty()){
            int x=erased[erased.size()-1];
            erased.pop_back();
            return x;
        }
        lst.emplace_back(0,0);
        return lst.size()-1;
    }
    void visit(int x){
        int cur=1,rk=1;
        for(int i=L-1;i>=0;i--){
            while(lst[lst[cur].nxt[i]].key<x){
                rk+=lst[cur].span[i];
                cur=lst[cur].nxt[i];
            }
            upd[i]={cur,rk};
        }
        return;
    }
    void insert(int x){
        visit(x);
        int tgt=newnode(),rk=upd[0].second+1,l=randlevel();
        lst[tgt]=node(x,l);
        for(int i=L-1;i>=0;i--){
            lst[upd[i].first].span[i]++;
            if(i<l){
                lst[tgt].nxt[i]=lst[upd[i].first].nxt[i];
                lst[tgt].span[i]=lst[upd[i].first].span[i]-rk+upd[i].second;
                lst[upd[i].first].nxt[i]=tgt;
                lst[upd[i].first].span[i]=rk-upd[i].second;
            }
        }
        return;
    }
    void erase(int x){
        visit(x);
        int tgt=lst[upd[0].first].nxt[0];
        for(int i=L-1;i>=0;i--){
            lst[upd[i].first].span[i]--;
            if(lst[upd[i].first].nxt[i]==tgt){
                lst[upd[i].first].nxt[i]=lst[tgt].nxt[i];
                lst[upd[i].first].span[i]+=lst[tgt].span[i];
            }
        }
        erased.push_back(tgt);
        return;
    }
    int rank(int x){
        visit(x);
        return upd[0].second;
    }
    int kth(int x){
        int cur=1,rk=0;
        for(int i=L-1;i>=0;i--){
            while(rk+lst[cur].span[i]<=x){
                rk+=lst[cur].span[i];
                cur=lst[cur].nxt[i];
            }
        }
        return lst[cur].key;
    }
    int prev(int x){
        visit(x);
        return lst[upd[0].first].key;
    }
    int next(int x){
        int cur=1,ans=Inf;
        for(int i=L-1;i>=0;i--){
            while(lst[lst[cur].nxt[i]].key<=x){
                cur=lst[cur].nxt[i];
            }
            ans=min(ans,lst[lst[cur].nxt[i]].key);
        }
        return ans;
    }
}List;
int main(){
    int n;
    cin>>n;
    while(n--){
        int op,x;
        cin>>op>>x;
        if(op==1){
            List.insert(x);
        }else if(op==2){
            List.erase(x);
        }else if(op==3){
            cout<<List.rank(x)<<'\n';
        }else if(op==4){
            cout<<List.kth(x)<<'\n';
        }else if(op==5){
            cout<<List.prev(x)<<'\n';
        }else{
            cout<<List.next(x)<<'\n';
        }
    }
    return 0;
}
```
