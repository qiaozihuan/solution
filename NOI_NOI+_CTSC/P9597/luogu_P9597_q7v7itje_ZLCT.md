# [JOI Open 2018] 猫或狗
## 题目翻译
~~没有猫狗的舞会~~\
给定一棵树，不断在节点上添加/删除一只猫/狗，每次操作后回答此时若想使得任意一对猫狗不在同一个连通块中至少需要断开几条边。
## solution
动态 dp 当然要用动态树写了。\
如果不会动态 dp 其实也没关系，我觉得会 LCT 你就肯定会动态 dp 了。
### step 1 normal dp
我们先不考虑动态，思考一下一次操作如何计算答案。\
这是一个比较经典的树形 dp，我们可以设 $f_{u,0/1/2}$ 表示点 $u$ 子树最终连通块中 **什么也不剩/只剩下猫/只剩下狗** 所需删除最少的边数。\
但是此时我们会有一种情况不好考虑，若一个点的子树中没有猫/狗，那我们理论上还需要将 $f_{u,1/2}$ 的初始值设为 $\infty$。\
但是我们发现我们可以将状态设为 $f_{u,0/1/2}$ 表示点 $u$ 子树最终连通块中 **什么也不剩/最多只剩下猫/最多只剩下狗** 所需删除最少的边数。\
这样很显然不会影响我们的转移，因为若剩下子树中无猫/狗，则说明 $f_{u,1/2}=f_{u,0}$，则我们可以认为转移时都从 $f_{u,0}$ 转移而来。\
那我们就会有以下转移：
$$
f_{u,0}=\sum\limits_{v\in son_u}\min(f_{v,0},f_{v,1}+1,f_{v,2}+1)
$$
$$
f_{u,1}=\sum\limits_{v\in son_u}\min(f_{v,0},f_{v,1},f_{v,2}+1)
$$
$$
f_{u,2}=\sum\limits_{v\in son_u}\min(f_{v,0},f_{v,1}+1,f_{v,2})
$$
但是注意若点 $u$ 处为猫/狗，则 $f_{u,2/1}$ 应为 $\infty$，因为不可能满足状态定义的条件。\
于是我们就完成了一次答案的计算。\
我们考虑把它放进 LCT 当中。
### step 2 dp onto LCT
显然这个题需要维护子树信息，所以我们需要维护虚儿子的信息。\
你会发现这个题虚儿子的信息十分容易维护。\
由于 LCT 的虚边都是原树的边，所以我们可以按照朴素 dp 的转移进行转移。\
我们设 $fi_{u,0/1/2}$ 表示 $u$ 的虚子树 ***包括点 $u$*** 中的 dp 值，然后不难发现这满足可加性（前面转移都是求和，肯定满足可加性了）。\
那么我们只需要在实变虚时将 $f_{v}$ 的贡献按照上面的转移贡献到 $fi_{fa_v}$ 即可，当然不要忘了虚边实时将贡献减去。
### step 3 chain son
这里的 chain son 代表实儿子，但是实儿子在树上不是真实的儿子，这个如果翻译成 real son 就很逆天。\
这道题难点就在对于实链的处理比较麻烦，因为这道题需要按照深度依次 dp，所以我们不能只和求 $sum,max$ 一样简单地考虑左右实儿子进行 dp。\
那么这时候我们就需要一个可以在 dp 时保留 dp 顺序的东西。
### step 4 matrix with dp
我们知道矩阵是一个好东西，因为它没有交换律，所以我们可以通过左乘右乘来使得其保持运算顺序不变。\
首先根据 LCT 的性质，每个实边连接的树都表示一条原树上的链，所以我们可以保证其深度一定互不相同。\
接下来根据二叉搜索树的性质，每个点的左子树中的节点都比它深度浅，每个点的右子树中的节点都比它深度大，于是我们若将 $f,fi$ 都用矩阵表示出来，分别为 $F,G$，则转移就可以写成：
$$
F_u=F_{lson_u}\otimes G_{u}\otimes F_{rson_u}
$$
其中 $f$ 的矩阵既然为答案矩阵，我们就需要先确定它：
$$
F_u=\begin{bmatrix}f_{u,0} \\ f_{u,1} \\ f_{u,2}\end{bmatrix}
$$
那么根据最开始的转移方程我们可以写出对应 $fi$ 的方程形式
$$
G_u=\begin{bmatrix}fi_{u,0} & fi_{u,0}+1 & fi_{u,0}+1 \\ fi_{u,1} & fi_{u,1} & fi_{u,1}+1 \\ fi_{u,2} & fi_{u,2}+1 & fi_{u,2}\end{bmatrix}
$$
那根据一开始转移时强调的，若点 $u$ 本身有猫/狗，则要把对应的另一项的 $F,G$ 值处理成 $\infty$。\
注意这里因为以后可能会将该点的猫/狗拿掉，所以这里处理 $\infty$ 时要加上一个 $\infty$ 而不是赋值。
## 总结
其实你会发现动态 dp 没有什么高深的东西，如果从 LCT 角度理解，仅仅是通过矩阵来限定转移的顺序，这个点在许多 LCT 的题目中也是一种十分实用的技巧。\
注：若你在 LOJ 上提交，引用 `catdog.h` 时要用 `#include "catdog.h"`
## code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int inf=1e8+7;
int read(){
    int res=0,f=1;char c=getchar();
    while(c<'0'||c>'9'){if(c=='-')f=-f;c=getchar();}
    while(c>='0'&&c<='9'){res=(res<<3)+(res<<1)+(c^48);c=getchar();}
    return f*res;
}
void print(int x){
    if(x<0){putchar('-');x=-x;}
    if(x>9)print(x/10);
    putchar((x%10)^48);
}
struct matrix{
    int g[3][3];
    void output(){
        cout<<"\n_______________\n";
        for(int i=0;i<3;++i,putchar('\n')){
            for(int j=0;j<3;++j,putchar(' ')){
                cout<<g[i][j];
            }
        }
        cout<<"__________________\n";
    }
    friend matrix operator *(matrix &A,matrix &B){
        matrix res;
        res.g[0][0]=min({A.g[0][0]+B.g[0][0],A.g[0][1]+B.g[1][0],A.g[0][2]+B.g[2][0]});
        res.g[0][1]=min({A.g[0][0]+B.g[0][1],A.g[0][1]+B.g[1][1],A.g[0][2]+B.g[2][1]});
        res.g[0][2]=min({A.g[0][0]+B.g[0][2],A.g[0][1]+B.g[1][2],A.g[0][2]+B.g[2][2]});
        res.g[1][0]=min({A.g[1][0]+B.g[0][0],A.g[1][1]+B.g[1][0],A.g[1][2]+B.g[2][0]});
        res.g[1][1]=min({A.g[1][0]+B.g[0][1],A.g[1][1]+B.g[1][1],A.g[1][2]+B.g[2][1]});
        res.g[1][2]=min({A.g[1][0]+B.g[0][2],A.g[1][1]+B.g[1][2],A.g[1][2]+B.g[2][2]});
        res.g[2][0]=min({A.g[2][0]+B.g[0][0],A.g[2][1]+B.g[1][0],A.g[2][2]+B.g[2][0]});
        res.g[2][1]=min({A.g[2][0]+B.g[0][1],A.g[2][1]+B.g[1][1],A.g[2][2]+B.g[2][1]});
        res.g[2][2]=min({A.g[2][0]+B.g[0][2],A.g[2][1]+B.g[1][2],A.g[2][2]+B.g[2][2]});
        return res;
//        vector<pair<pair<int,int>,pair<int,int> > >vec[3][3];
//        for(int k=0;k<3;++k){
//            for(int i=0;i<3;++i){
//                for(int j=0;j<3;++j){
//                    vec[i][j].push_back({{i,k},{k,j}});
//                }
//            }
//        }
//        for(int i=0;i<3;++i){
//            for(int j=0;j<3;++j){
//                printf("res.g[%d][%d]=min({A.g[%d][%d]+B.g[%d][%d],A.g[%d][%d]+B.g[%d][%d],A.g[%d][%d]+B.g[%d][%d]});\n",i,j,vec[i][j][0].first.first,vec[i][j][0].first.second,vec[i][j][0].second.first,vec[i][j][0].second.second,vec[i][j][1].first.first,vec[i][j][1].first.second,vec[i][j][1].second.first,vec[i][j][1].second.second,vec[i][j][2].first.first,vec[i][j][2].first.second,vec[i][j][2].second.first,vec[i][j][2].second.second);
//            }
//        }
//        return res;
    }
};
const int N=1e5+666;
struct node{
    int son[2],fa;
    matrix f,fi;
}tr[N];
int col[N];
bool notroot(int x){
    return tr[tr[x].fa].son[0]==x||tr[tr[x].fa].son[1]==x;
}
void pushup(int x){
    tr[x].f=tr[x].fi;
    if(tr[x].son[0])tr[x].f=tr[tr[x].son[0]].f*tr[x].f;
    if(tr[x].son[1])tr[x].f=tr[x].f*tr[tr[x].son[1]].f;
}
void rotate(int x){
    int y=tr[x].fa,z=tr[y].fa;
    int k=tr[y].son[1]==x;
    if(notroot(y)){
        tr[z].son[tr[z].son[1]==y]=x;
    }
    tr[x].fa=z;
    tr[y].son[k]=tr[x].son[k^1];
    tr[tr[x].son[k^1]].fa=y;
    tr[x].son[k^1]=y;
    tr[y].fa=x;
    pushup(y);
    pushup(x);
}
void splay(int x){
    while(notroot(x)){
        int y=tr[x].fa,z=tr[y].fa;
        if(notroot(y))rotate((tr[y].son[1]==x)^(tr[z].son[1]==y)?x:y);
        rotate(x);
    }
}
void access(int x){
    for(int y=0;x;x=tr[x].fa){
        splay(x);
        if(y){
            tr[x].fi.g[0][0]-=min({tr[y].f.g[0][0],tr[y].f.g[1][0]+1,tr[y].f.g[2][0]+1});
            tr[x].fi.g[1][1]-=min({tr[y].f.g[0][0],tr[y].f.g[1][0],tr[y].f.g[2][0]+1});
            tr[x].fi.g[2][2]-=min({tr[y].f.g[0][0],tr[y].f.g[1][0]+1,tr[y].f.g[2][0]});
            tr[x].fi.g[0][1]=tr[x].fi.g[0][2]=tr[x].fi.g[0][0]+1;
            tr[x].fi.g[1][0]=tr[x].fi.g[1][1];tr[x].fi.g[1][2]=tr[x].fi.g[1][1]+1;
            tr[x].fi.g[2][0]=tr[x].fi.g[2][2];tr[x].fi.g[2][1]=tr[x].fi.g[2][2]+1;
        }
        if(tr[x].son[1]){
//            cout<<"("<<x<<','<<tr[x].son[1]<<")\n";
//            tr[tr[x].son[1]].f.output();tr[x].fi.output();
            tr[x].fi.g[0][0]+=min({tr[tr[x].son[1]].f.g[0][0],tr[tr[x].son[1]].f.g[1][0]+1,tr[tr[x].son[1]].f.g[2][0]+1});
            tr[x].fi.g[1][1]+=min({tr[tr[x].son[1]].f.g[0][0],tr[tr[x].son[1]].f.g[1][0],tr[tr[x].son[1]].f.g[2][0]+1});
            tr[x].fi.g[2][2]+=min({tr[tr[x].son[1]].f.g[0][0],tr[tr[x].son[1]].f.g[1][0]+1,tr[tr[x].son[1]].f.g[2][0]});
            tr[x].fi.g[0][1]=tr[x].fi.g[0][2]=tr[x].fi.g[0][0]+1;
            tr[x].fi.g[1][0]=tr[x].fi.g[1][1];tr[x].fi.g[1][2]=tr[x].fi.g[1][1]+1;
            tr[x].fi.g[2][0]=tr[x].fi.g[2][2];tr[x].fi.g[2][1]=tr[x].fi.g[2][2]+1;
//            tr[x].fi.output();
        }
        tr[x].son[1]=y;
        pushup(x);
        y=x;
    }
}
vector<int>G[N];
void dfs(int u,int fa){
    tr[u].fi.g[0][1]=tr[u].fi.g[0][2]=tr[u].fi.g[1][2]=tr[u].fi.g[2][1]=1;
    tr[u].f=tr[u].fi;
    for(int v:G[u]){
        if(v==fa)continue;
        tr[v].fa=u;
        dfs(v,u);
    }
}
void initialize(int n,vector<int>A,vector<int>B){
    for(int i=0;i<n-1;++i){
        G[A[i]].push_back(B[i]);
        G[B[i]].push_back(A[i]);
    }
    dfs(1,1);
}
void printlink(int x){
    if(tr[x].son[0])printlink(tr[x].son[0]);
    cout<<x<<' ';
    if(tr[x].son[1])printlink(tr[x].son[1]);
}
void debug(int x){
    cout<<"\n???";printlink(x);cout<<"???\n";
    tr[1].fi.output();tr[2].fi.output();tr[3].fi.output();
}
int cat(int x){
    access(x);
    splay(x);
    col[x]=1;
    tr[x].fi.g[0][0]+=inf;
    tr[x].fi.g[2][2]+=inf;
    tr[x].fi.g[0][1]=tr[x].fi.g[0][2]=tr[x].fi.g[0][0]+1;
    tr[x].fi.g[2][0]=tr[x].fi.g[2][2];tr[x].fi.g[2][1]=tr[x].fi.g[2][2]+1;
    pushup(x);
//    debug(x);
    return min({tr[x].f.g[0][0],tr[x].f.g[1][0],tr[x].f.g[2][0]});
}
int dog(int x){
    access(x);
    splay(x);
    col[x]=2;
    tr[x].fi.g[0][0]+=inf;
    tr[x].fi.g[1][1]+=inf;
    tr[x].fi.g[0][1]=tr[x].fi.g[0][2]=tr[x].fi.g[0][0];
    tr[x].fi.g[1][0]=tr[x].fi.g[1][1];tr[x].fi.g[1][2]=tr[x].fi.g[1][1]+1;
    pushup(x);
//    debug(x);
    return min({tr[x].f.g[0][0],tr[x].f.g[1][0],tr[x].f.g[2][0]});
}
int neighbor(int x){
    access(x);
    splay(x);
    if(col[x]==1){
        tr[x].fi.g[0][0]-=inf;
        tr[x].fi.g[2][2]-=inf;
        tr[x].fi.g[0][1]=tr[x].fi.g[0][2]=tr[x].fi.g[0][0]+1;
        tr[x].fi.g[2][0]=tr[x].fi.g[2][2];tr[x].fi.g[2][1]=tr[x].fi.g[2][2]+1;
    }else{
        tr[x].fi.g[0][0]-=inf;
        tr[x].fi.g[1][1]-=inf;
        tr[x].fi.g[0][1]=tr[x].fi.g[0][2]=tr[x].fi.g[0][0];
        tr[x].fi.g[1][0]=tr[x].fi.g[1][1];tr[x].fi.g[1][2]=tr[x].fi.g[1][1]+1;
    }
    col[x]=0;
    pushup(x);
//    debug(x);
    return min({tr[x].f.g[0][0],tr[x].f.g[1][0],tr[x].f.g[2][0]});
}
```
