脑子没转过来弯怎么办，启发如果对每个点计算和定点的贡献并且不好计算的话,计算定点对每个点的贡献可能是个好方法。

对于一个点而言，只有它到最远点的链上的节点可能产生贡献。而一个点的最远点是直径的两个端点中的一个，所以以这两个端点为基准分别计算每个点的答案取 $\max$ 就可以了。

转化后的问题变成了每个点到根都有一些点，希望找到该点的距离独特的那些点。一个点不合法意味着其距离不独特，考虑造成其不合法，也就是距离和它相同的点的位置。这个点只可能在当前点的子树内或者子树外。如果这个点在子树外的话，一定会导致在某个祖先处造成损失，所以只需要考虑第一种情况。

考虑维护一个集合 $s$ 表示在祖先处未被淘汰的点集，考虑如何向下转移。对于长儿子，把集合中不大于次长链的元素剔除就可以了；对于短孩子，把集合中不大于长儿子的元素剔除即可，此时还可以统计该点的答案。

需要注意的是完成一个点的遍历之后不需要把剔除的元素再 push，否则复杂度是错误的。正确性考虑不 push 回去只可能在某个祖先的短儿子处造成问题，而如果存在一种方案使得长儿子中不合法，短儿子中也一定可以找到一种方案使之不合法，因为在短儿子处一定可以搓出来一个和长儿子一样的方案使得这个点不合法。

颜色数量简单维护即可。

```cpp
#include<bits/stdc++.h>
// #define feyn
using namespace std;
const int N=200010;
inline void read(int &wh){
    wh=0;int f=1;char w=getchar();
    while(w<'0'||w>'9'){if(w=='-')f=-1;w=getchar();}
    while(w<='9'&&w>='0'){wh=wh*10+w-'0';w=getchar();}
    wh*=f;return;
}

struct edge{
    int t,nxt;
}e[N<<1];
int head[N],esum;
inline void add(int fr,int to){
    e[++esum]=(edge){to,head[fr]};
    head[fr]=esum;
}

int anPl,anData;
void findLen(int wh,int fa,int nowData){
    if(nowData>anData)anData=nowData,anPl=wh;
    for(int i=head[wh],th;i;i=e[i].nxt){
        if((th=e[i].t)==fa)continue;
        findLen(th,wh,nowData+1);
    }
}

int m,n,co[N],an[N];

int coNum[N],coAns;
inline void ch(int wh,int val){
    wh=co[wh];
    if(coNum[wh])coAns--;
    coNum[wh]+=val;
    if(coNum[wh])coAns++;
}

int son[N],dep[N],mxDep[N],cDep[N];
void dfs(int wh,int fa){
    dep[wh]=mxDep[wh]=dep[fa]+1;
    for(int i=head[wh],th;i;i=e[i].nxt){
        if((th=e[i].t)==fa)continue;
        dfs(th,wh);
        if(mxDep[th]>mxDep[son[wh]]){
            son[wh]=th;
            cDep[wh]=mxDep[wh];
            mxDep[wh]=mxDep[th];
        }
        else cDep[wh]=max(cDep[wh],mxDep[th]);
    }
}

int tim=0;

stack<int>sta;
void hanghang(int wh,int fa){
    if(fa){
        sta.push(fa);
        ch(fa,1);
    }
    vector<int>rec;
    if(son[wh]){
        while(!sta.empty()){
            ++tim;
            int now=sta.top();
            if(dep[now]+cDep[wh]>=dep[wh]*2){
                rec.push_back(now);
                sta.pop();ch(now,-1);
            }
            else break;
        }
        hanghang(son[wh],wh);
    }
    while(!sta.empty()){
        ++tim;
        int now=sta.top();
        if(dep[now]+mxDep[wh]>=dep[wh]*2){
            rec.push_back(now);
            sta.pop();ch(now,-1);
        }
        else break;
    }
    an[wh]=max(an[wh],coAns);
    for(int i=head[wh],th;i;i=e[i].nxt){
        if((th=e[i].t)==fa||(th=e[i].t)==son[wh])continue;
        hanghang(th,wh);
    }
    if(sta.empty()==false&&sta.top()==fa){
        sta.pop();ch(fa,-1);
    }
}

void solve(int rt){
    memset(son,0,sizeof(son));
    memset(dep,0,sizeof(dep));
    memset(cDep,0,sizeof(cDep));
    memset(mxDep,0,sizeof(mxDep));
    dfs(rt,0);
    hanghang(rt,0);
}

signed main(){
	
    #ifdef feyn
    freopen("in.txt","r",stdin);
    freopen("out.txt","w",stdout);
    #endif

    read(m);read(n);
    for(int i=1;i<m;i++){
        int s1,s2;read(s1);read(s2);
        add(s1,s2);add(s2,s1);
    }
    for(int i=1;i<=m;i++)read(co[i]);
    anData=0;findLen(1,0,1);
    int ss=anPl;anData=0;
    findLen(ss,0,1);int tt=anPl;

    solve(ss);
    solve(tt);
    for(int i=1;i<=m;i++)printf("%d\n",an[i]);

    return 0;
}
```
