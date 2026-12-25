大腿队友 [bdzzj](https://www.luogu.com.cn/user/548975) 想的一个神秘做法。

~~考虑分治乘法~~

考虑到如果不存在连续的 `1111`，那么总共有值的个数不超过 $\dfrac n2$，直接分治代价 $\dfrac {n\log n}2$ 可以接受。如果存在很多连续的 `1111`，我们通过神秘方法让他们重复利用。

考虑先把所有连续段拆成 $\log$ 段长度均为 $2^k$ 的东西，然后我们从 $d$ 从大到小枚举，维护集合 $T$ 初始为空，进行以下操作：

- $T\cup (T\times 2^k)\to T$

- 把所有恰好为 $2^k$ 的段的左端分治加入集合。

~~注意到这个算法看起来很对，所以它过了。~~

注意到我们对于单独一个长度为 $2^k$ 的段，它的代价是 $3\times2^k$。如果我们和别的段合并，比如说 $2^x$ 和 $2^y$ 合并 $(x\le y)$，会在 $2^{x}$ 出额外贡献一次，贡献的代价是 $2^{y-x}$。并且我们在每一层中间合并时，可以考虑把 $T,(T\times 2^k)$ 和一些大小为 $1$ 的集合启发式，每次拿出最小的两个合并。感觉很对，但是不太会证也不太会卡。`01` 交替可以卡到 $\dfrac {n\log n}2$，其他的未知，但是能过。欢迎 hack。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1<<19;
int n,m,b[N],k,t=1;
char s[N];
struct node{
    int l,r;
}a[N];
struct upd{
    int op,x,y;
};
int cnt;
vector<upd> ans;
void ins(int op,int x,int y=0){
    ++cnt,ans.push_back({op,x,y});
}
struct Node{
    int x,y;
    bool operator<(const Node h)const{return y>h.y;}
};
priority_queue<Node> q;
int s1;
vector<int> p[20];
signed main(){
    scanf("%d\n%s",&n,s+1);
//	n=500000;srand(time(0));
//	for(int i=1;i<=n;i++){
//		s[i]=(rand()&1)?'1':'0';
//	}
    for(int i=1;i<=n;i++){
        b[i]=s[i]-'0';
        if(b[i]){
            if(!m||a[m].r!=i-1)a[++m]={i,i};
            else a[m].r=i;
        }
    }
    int mx=1;
//	for(int i=1;i<=m;i++)printf("%d %d\n",a[i].l,a[i].r);
    for(int i=2;i<=m;i++){
        if(a[i].r-a[i].l>a[mx].r-a[mx].l)mx=i;
    }
    while(t<=a[mx].r-a[mx].l+1)t<<=1,++k;
    --k,t>>=1;
    for(int i=1;i<=m;i++){
        int l=a[i].l,d=a[i].r-a[i].l+1;
        for(int j=k;j>=0;j--){
            if(d>>j&1)p[j].push_back(l),l+=1<<j;
        }
    }
    for(int i=k;i>=0;i--){
        for(int j:p[i]){
            ins(1,j),++s1;
            q.push({cnt,1});
        }
        while(q.size()>1){
            Node u=q.top();q.pop();
            Node v=q.top();q.pop();
            ins(2,u.x,v.x);
            s1+=u.y+v.y;
            q.push({cnt,u.y+v.y});
        }
        if(i==0)break;
        Node u=q.top();
        ins(3,u.x,1<<i-1),s1+=u.y;
        q.push({cnt,u.y});
    }
    if(ans.size()>1000000){
        while(1)ins(1,1,1);
    }
    if(s1>=5000000){
        exit(-1);
    }
    printf("%d\n",ans.size());
    for(upd t:ans){
        if(t.op==1)printf("%d %d\n",t.op,t.x);
        else printf("%d %d %d\n",t.op,t.x,t.y);
    }
}
```
