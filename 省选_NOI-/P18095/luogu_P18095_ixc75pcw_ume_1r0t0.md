咋这个做法没人放题解区，感觉场上最优解得是这么搞吧（当然场上我们并没有过（队友差全是 $a_3$ 的构造），因此这也可能是事后诸葛亮）。

考虑如何对现有树进行扩展，如果是 $1$ 可以往外伸出一个节点，$2$ 可以回去一个节点然后伸出来。唯一麻烦的是 $3$，要回到上个点之后找一个邻居然后伸出去。

注意到条件里有个 $n \ge 8$，很有可能是构造地基然后搭上去。你思考怎么样的树和 p 是可以往后任意搭的，容易发现只需要树上存在距离最后一个节点距离为 $2$ 的点即可。

于是暴力跑 $n=8$ 的所有树和 $p$，发现只有 $a=c=0$ 没跑出来，这当然也不能出来啊，奇偶性是不对的。于是做完了，对着地基做增量构造即可。

暴力打表程序之前订题的时候写的，现在早丢了，下面放一下打完之后的表和后续构造的处理吧。

```cpp
#include<bits/stdc++.h>
#include<cassert>
#define ll long long
#define ull unsigned long long
#define mkp make_pair
#define mkt make_tuple
#define ld long double
using namespace std;
const int maxn=3e6+7;
const int inf=1e9;
const int mod=1e9+7;
const ld eps=1e-9;
int n,a,b,c;
pair<array<int,8>,array<int,8> >val[8][8];
int p[maxn];
int dis[9][9];
void solve(){
    cin>>n>>a>>b>>c;
    if(a==0&&c==0){
        cout<<-1<<endl;
        return;
    }
    pair<array<int,8>,array<int,8> >chs;
    for(int aa=0;aa<8;aa++){
        for(int bb=0;bb<8;bb++){
            int cc=7-aa-bb;
            if(cc<0)continue;
            if(aa==0&&cc==0)continue;
            if(aa<=a&&bb<=b&&cc<=c){
                chs=val[aa][bb];
                a-=aa;b-=bb;c-=cc;
                goto ski;
            }
        }
    }
    ski:;
    vector<pair<int,int> >edge;
    for(int i=1;i<8;i++)edge.emplace_back(mkp(i+1,chs.first[i]+1));
    for(int i=0;i<8;i++)p[i+1]=chs.second[i]+1;
    for(int i=1;i<=8;i++){
        for(int j=1;j<=8;j++){
            dis[i][j]=(i==j?0:inf);
        }
    }
    for(auto [u,v]:edge)dis[u][v]=dis[v][u]=1;
    for(int k=1;k<=8;k++){
        for(int i=1;i<=8;i++){
            for(int j=1;j<=8;j++){
                dis[i][j]=min(dis[i][j],dis[i][k]+dis[k][j]);
            }
        }
    }
    int x=1;while(dis[p[8]][p[x]]!=2)x++;
    int A=1,B=p[x];
    while(A==B||A==p[8]||dis[p[8]][A]+dis[A][B]!=dis[p[8]][B])A++;
    int tot=8;
    while(c--){
        edge.emplace_back(mkp(B,++tot));
        p[tot]=tot;
        swap(A,B);
    }
    while(b--){
        edge.emplace_back(mkp(A,++tot));
        p[tot]=tot;
    }
    while(a--){
        A=p[tot];
        edge.emplace_back(mkp(A,++tot));
        p[tot]=tot;
    }
    for(auto [u,v]:edge)cout<<u<<' '<<v<<endl;
    for(int i=1;i<=n;i++)cout<<p[i]<<' ';cout<<endl;
}
signed main(){
    ios::sync_with_stdio(0);
    val[0][0]=mkp(array<int,8>{0,0,0,0,1,1,2,4},array<int,8>{0,7,5,2,4,3,6,1});
    val[0][1]=mkp(array<int,8>{0,0,0,0,1,1,2,2},array<int,8>{0,4,2,5,3,6,1,7});
    val[0][2]=mkp(array<int,8>{0,0,0,0,0,1,1,1},array<int,8>{0,5,2,6,3,7,4,1});
    val[0][3]=mkp(array<int,8>{0,0,0,0,0,1,1,1},array<int,8>{0,5,2,1,3,6,4,7});
    val[0][4]=mkp(array<int,8>{0,0,0,0,0,0,1,1},array<int,8>{0,6,2,1,3,4,7,5});
    val[0][5]=mkp(array<int,8>{0,0,0,0,0,0,1,1},array<int,8>{0,6,2,1,3,4,5,7});
    val[0][6]=mkp(array<int,8>{0,0,0,0,0,0,0,1},array<int,8>{0,7,2,1,3,4,5,6});
    val[1][0]=mkp(array<int,8>{0,0,0,0,0,1,1,2},array<int,8>{0,1,7,3,5,2,6,4});
    val[1][1]=mkp(array<int,8>{0,0,0,0,0,1,1,1},array<int,8>{0,1,2,5,3,6,4,7});
    val[1][2]=mkp(array<int,8>{0,0,0,0,0,0,1,1},array<int,8>{0,1,2,3,6,4,7,5});
    val[1][3]=mkp(array<int,8>{0,0,0,0,0,0,1,1},array<int,8>{0,1,2,3,4,6,5,7});
    val[1][4]=mkp(array<int,8>{0,0,0,0,0,0,0,1},array<int,8>{0,1,2,3,4,5,7,6});
    val[1][5]=mkp(array<int,8>{0,0,0,0,0,0,0,1},array<int,8>{0,1,2,3,4,5,6,7});
    val[1][6]=mkp(array<int,8>{0,0,0,0,0,0,0,0},array<int,8>{0,1,2,3,4,5,6,7});
    val[2][0]=mkp(array<int,8>{0,0,0,0,0,1,1,1},array<int,8>{0,1,5,2,6,3,7,4});
    val[2][1]=mkp(array<int,8>{0,0,0,0,0,0,1,1},array<int,8>{1,0,2,3,6,4,7,5});
    val[2][2]=mkp(array<int,8>{0,0,0,0,0,0,1,1},array<int,8>{0,1,6,2,3,4,7,5});
    val[2][3]=mkp(array<int,8>{0,0,0,0,0,0,0,1},array<int,8>{1,0,2,3,4,5,7,6});
    val[2][4]=mkp(array<int,8>{0,0,0,0,0,0,0,1},array<int,8>{0,1,7,2,3,4,5,6});
    val[2][5]=mkp(array<int,8>{0,0,0,0,0,0,0,0},array<int,8>{1,0,2,3,4,5,6,7});
    val[3][0]=mkp(array<int,8>{0,0,0,0,0,1,1,1},array<int,8>{0,2,5,1,6,3,7,4});
    val[3][1]=mkp(array<int,8>{0,0,0,0,0,0,1,1},array<int,8>{1,6,2,0,3,4,7,5});
    val[3][2]=mkp(array<int,8>{0,0,0,0,0,0,1,1},array<int,8>{0,2,3,4,6,1,7,5});
    val[3][3]=mkp(array<int,8>{0,0,0,0,0,0,0,1},array<int,8>{1,7,2,0,3,4,5,6});
    val[3][4]=mkp(array<int,8>{0,0,0,0,0,0,0,1},array<int,8>{2,0,3,4,5,6,1,7});
    val[4][0]=mkp(array<int,8>{0,0,0,0,0,1,1,1},array<int,8>{2,0,3,5,1,6,4,7});
    val[4][1]=mkp(array<int,8>{0,0,0,0,0,0,1,1},array<int,8>{2,0,3,4,6,1,7,5});
    val[4][2]=mkp(array<int,8>{0,0,0,0,0,0,1,1},array<int,8>{2,0,3,4,5,6,1,7});
    val[4][3]=mkp(array<int,8>{0,0,0,0,0,0,1,2},array<int,8>{6,1,0,3,4,5,2,7});
    val[5][0]=mkp(array<int,8>{0,0,0,0,0,1,1,2},array<int,8>{2,7,3,0,4,5,1,6});
    val[5][1]=mkp(array<int,8>{0,0,0,0,0,1,1,2},array<int,8>{5,1,6,3,0,4,2,7});
    val[5][2]=mkp(array<int,8>{0,0,0,0,0,1,2,5},array<int,8>{6,2,0,3,4,1,5,7});
    val[6][0]=mkp(array<int,8>{0,0,0,0,1,1,2,4},array<int,8>{6,2,0,3,5,1,4,7});
    val[6][1]=mkp(array<int,8>{0,0,0,0,1,2,4,5},array<int,8>{6,4,1,0,3,2,5,7});
    val[7][0]=mkp(array<int,8>{0,0,0,1,2,3,4,5},array<int,8>{6,4,2,0,1,3,5,7});
    int T;cin>>T;
    while(T--)solve();
	return 0;
}
/*
1
10 3 0 6

*/
```
