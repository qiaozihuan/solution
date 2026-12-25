### 思路

首先一上来，题目告诉你交点很少，而且你看他问你的东西就感觉到，把所有交点找出来是有用的。

事实上，如果你把左边按顺序写成一个 $1\sim n$ 的排列，右边的位置填上这条线左端点的数的话，你会得到一个排列 $p$，然后交点个数就是 $p$ 的逆序对个数。

于是你要在可接受的复杂度内找出 $p$ 的所有逆序对。这个是好做的，按照 $n\sim 1$ 的顺序往里加数，每次加入一个数，用你喜欢的数据结构比方说 set 维护所有已加入的数及其位置，然后从小到大扫所有位置即可得到所有逆序对。

然后你就得到了若干对 $(i,j)$，需要求出它们的交点。这个仍然是简单的，使用初中学习的相似三角形即可（比例关系很显然，把图画出来即可）。

接下来，你发现 $c$ 和 $a,b$ 的贡献是分开的，所以可以分开考虑。

我们先考虑 $c$ 的贡献。

相当于问你有多少个点被包含在一坨斜着的正方形里。我们用曼哈顿转切比雪夫的 trick，把一个点 $(x,y)$ 变为 $(x+y,x-y)$，然后这个正方形就正过来了。直接上扫描线就行。实现的话大概就是在扫到矩形左边的时候加上 $1$，扫到右边的时候减去 $1$，然后查询一个时刻一个位置是不是非 $0$（但是可能有一些地方要加上或者减去 $1$ 之类的，问题不大总之）。

然后 $c$ 的贡献就算完了。接下来考虑 $a$ 和 $b$ 的贡献。

首先，我对于每个交点都让它交换，这样最后的排列是合法的，且不难发现这个一定是最小答案或最大答案之一，另一个答案则是尽可能少交换。

于是问题变成最少要交换多少次才行。

考虑连边 $i\rightarrow p_i$，那么会形成若干个环，我们宣称最小操作次数是 $n$ 减去环的个数。

这是因为，我对于每个环，除了最后一次每次都至多归位一个元素，最后一次能归位两个元素，所以需要环长减一次操作才行，最后全加起来就是 $n$ 减去环的个数。

实现上可能有一点困难，但是其实不算特别难写。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define double long double
#define N 2000005
#define inf 2e18
#define mod 1000000007
#define pii pair<int,int>
#define pdd pair<double,double>
#define x first
#define y second
using namespace std;
int Tc=1,n,A,B,C,xst,xed,len,k,y[N][2];
struct node{
    int p,q,r;
}x[N];
int a[N],b[N],pos[N];
pii t[N];
double xx[N],yy[N];
int cx,cy;
struct bit{
    int c[N];
    void add(int x,int v){
        while(x<=cy){
            c[x]+=v;
            x+=x&-x;
        }
    }
    int qry(int x){
        int res=0;
        while(x){
            res+=c[x];
            x-=x&-x;
        }
        return res;
    }
}c;
vector<int>q1[N];
struct qry{
    int op,l,r;
};
vector<qry>q2[N];
bool st[N];
int tot;
void dfs(int u){
    if(st[u])return;
    st[u]=1;
    dfs(pos[u]);
}
void solve(int cs){
    if(!cs)return;
    cin>>n>>A>>B>>C>>xst>>xed;
    len=xed-xst;
    for(int i=1;i<=n;i++){
        cin>>y[i][0];
    }
    for(int i=1;i<=n;i++){
        cin>>y[i][1];
    }
    cin>>k;
    for(int i=1;i<=k;i++){
        cin>>x[i].p>>x[i].q>>x[i].r;
    }
    vector<pdd>cro;
    {//1.把所有交点搞出来
        for(int i=1;i<=n;i++){
            a[i]=i;
        }
        for(int i=1;i<=n;i++){
            t[i]={y[i][1],i};
        }
        sort(t+1,t+n+1);
        for(int i=1;i<=n;i++){
            b[i]=t[i].y;
            pos[b[i]]=i;
        }
        set<pii>s;
        vector<pii>all;
        for(int i=n;i;i--){
            auto it=s.begin();
            if(it==s.end()){
                s.insert({pos[i],i});
                continue;
            }
            while((it->x)<pos[i]){
                all.push_back({i,it->y});
                it++;
                if(it==s.end())break;
            }
            s.insert({pos[i],i});
        }
        for(auto it:all){
            int i=it.x,j=it.y;
            int sum=abs(y[i][0]-y[j][0])+abs(y[i][1]-y[j][1]);
            double X=(double)abs(y[i][0]-y[j][0])/sum*len+xst;
            double Y=(double)abs(y[i][0]-y[j][0])/sum*(y[i][1]-y[i][0])+y[i][0];
            cro.push_back({X,Y});
        }
    }
    int res=0;
    {//2.扫描线，计算C的贡献
        for(auto &it:cro){
            double x=it.x,y=it.y;
            it.x=x+y;
            it.y=x-y;
            xx[++cx]=it.x;
            yy[++cy]=it.y;
        }
        for(int i=1;i<=k;i++){
            int X=x[i].p,Y=x[i].q;
            x[i].p=X+Y;
            x[i].q=X-Y;
            xx[++cx]=x[i].p-x[i].r;
            xx[++cx]=x[i].p+x[i].r;
            yy[++cy]=x[i].q-x[i].r;
            yy[++cy]=x[i].q+x[i].r;
        }
        sort(xx+1,xx+cx+1);
        sort(yy+1,yy+cy+1);
        cx=unique(xx+1,xx+cx+1)-xx-1;
        cy=unique(yy+1,yy+cy+1)-yy-1;
        for(auto it:cro){
            int x=lower_bound(xx+1,xx+cx+1,it.x)-xx;
            int y=lower_bound(yy+1,yy+cy+1,it.y)-yy;
            q1[x].push_back(y);
        }
        for(int i=1;i<=k;i++){
            int x_1=lower_bound(xx+1,xx+cx+1,x[i].p-x[i].r)-xx;
            int x_2=lower_bound(xx+1,xx+cx+1,x[i].p+x[i].r)-xx;
            int y_1=lower_bound(yy+1,yy+cy+1,x[i].q-x[i].r)-yy;
            int y_2=lower_bound(yy+1,yy+cy+1,x[i].q+x[i].r)-yy;
            q2[x_1].push_back({1,y_1,y_2});
            q2[x_2+1].push_back({-1,y_1,y_2});
        }
        for(int i=1;i<=cx+1;i++){
            for(auto it:q2[i]){
                c.add(it.l,it.op);
                c.add(it.r+1,-it.op);
            }
            for(auto it:q1[i]){
                if(c.qry(it)){
                    res+=C;
                }
            }
        }
    }
    {//3.算答案
        int s1=res+cro.size()*A;
        int s2=res;
        for(int i=1;i<=n;i++){
            if(st[i])continue;
            tot++;
            dfs(i);
        }
        tot=n-tot;
        s2+=tot*A+(cro.size()-tot)*B;
        cout<<min(s1,s2)<<' '<<max(s1,s2)<<'\n';
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // cin>>Tc;
    for(int cs=1;cs<=Tc;cs++){
        solve(cs);
    }
    // cerr<<clock()*1.0/CLOCKS_PER_SEC<<'\n';
    // cerr<<(&st-&ed)/1048576.0<<'\n';
    return 0;
}
```
