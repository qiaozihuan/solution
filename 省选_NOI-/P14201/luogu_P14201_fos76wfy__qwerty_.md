## 写在开头

**一种伟大的思想：容斥**

## 题意转化

对题意稍加思考可以知道，唯一需要知道的信息是每个数字在多少区间里出现过。最主要的，是一个数字有没有出现过，和是不是在每个区间都出现过。

换句话说，如果以上这些信息已经知道，那这题的难度只有**橙**。

然而统计这样的信息正是本题的难度。暴力统计是 $\Omicron(nm)$ 的。

## 如何统计

对于相邻的两个 $a$ 相同位置，要统计有多少区间覆盖到其中两个中的至少一个，根据~~小学二年级学过的~~容斥的思想，自然是直接**相加**以后减去**共同部分**。同理，多个 $a$ 值相同位置以此类推，往下延伸即可。

## 关于“共同部分”

从左往右扫，如果想知道到达每个位置时有多少区间覆盖这个位置，按区间端点排序可以解决。

而“共同部分”，就是扫到一个位置时，统计上一个与该位置同 $a$ 的位置有多少区间会在本轮统计到即可。

因此，用线段树或树状数组动态维护到达每个点时覆盖了这个点的区间的信息，用当前点覆盖数减去上一个点覆盖数即可得到重合的区间数，就可以愉快的容斥了。

## Code

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e6+5;
int n,m;
struct Node{
    int l,r;
    bool operator <(const Node &a)const{return l<a.l;}
}t[N];
int a[N];
priority_queue<Node>q;
int bu[N];
int num[N];
int ans[N];
int c[N];
int lb(int x){return x&-x;}
void add(int i,int x){
    for(;i<N;i+=lb(i))
        c[i]+=x;
}
int ask(int i){
    int s=0;
    for(;i;i-=lb(i))
        s+=c[i];
    return s;
}
signed main(){
    ios::sync_with_stdio(0),cin.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++)
        cin>>a[i];
    for(int i=1;i<=m;i++)
        cin>>t[i].l>>t[i].r;
    sort(t+1,t+m+1);
    int pt=1;
    for(int i=1;i<=n;i++){
        while(pt<=m&&t[pt].l==i){
            q.push(Node{-t[pt].r,t[pt].l});
            add(t[pt].l,1);
            pt++;
        }
        while(!q.empty()&&(-q.top().l)<i){
            add(q.top().r,-1);
            q.pop();
        }
        num[a[i]]+=ask(i)-ask(bu[a[i]]);
        bu[a[i]]=i;
    }
    int cp=0;
    pt=0;
    for(int i=0;i<=n;i++){
        if(num[i]!=m)
            pt++;
        if(num[i+1]==0){
            ans[pt]=i+1;
            cp++;
        }
    }
    for(int i=pt+1;i<=n;i++)
        ans[i]=ans[i-1]+1;
    int lst=-1;
    if(num[0]==0)
        lst=0;
    for(int i=0;i<=n;i++){
        if(ans[i]){
            lst=ans[i];
            cout<<ans[i]<<"\n";
        }
        else
            cout<<lst<<"\n";
    }
    return 0;
}
```

## 写在最后

本文写于 CSP-S 2026 前夜，预祝 CSP rp++！

顺手给本题配个好图：

![](https://cdn.luogu.com.cn/upload/image_hosting/8iebxm57.png)
