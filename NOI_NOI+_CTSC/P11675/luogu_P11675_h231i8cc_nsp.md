其实这题挺好想的。

---

从 $(X,0)$ 到 经过的路线必然是沿着 $x$ 轴走一段，然后斜着走一段，最后沿着 $y$ 轴走一段。

将所有有交集的线段看成一**块**，一个块用四个值表示，$(lx,rx,ly,ry)$，$lx$ 和 $rx$ 分别表示一块线段中 $x$ 的最小值和最大值，$ly$ 和 $ry$ 分别表示一块线段中 $y$ 的最小值和最大值。显然不能从块的内部经过，但是可以沿着块的边缘走。一条线段 $(X',0) \rightarrow (0,Y')$ 可以看作 $(X',X',Y',Y')$ 的块。

考虑枚举块的 $lx,rx$ 作为在 $x$ 轴上移动的结束点，分讨求出从这个位置出发可达的离 $(0,Y)$ 最近的点 $(0,newy)$，然后求出距离即为这个 $x$ 的贡献。当一个块并入其它块时，$lx,rx$ 的贡献都要更新为无穷大。

当产生一个新块时，这个块的前一个块的 $rx$ 产生的贡献和后一个块的 $lx$ 产生的贡献都要更新，因为从这两个位置出发能到达的离 $(0,Y)$ 最近的 $(0,newy)$ 可能发生了变动。

另外要特殊处理在 $x$ 轴上移动距离为 $0$ 的情况。特判分讨即可。

很多 $x$ 的贡献取最小值带并且动态更新可以用线段树实现。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define N 1000010
#define M 300010
#define INF 0x3f3f3f3f
#define lowbit(x) (x&-x)
#define pii pair<int,int>
#define cpx complex<double>
#define poly vector<ll>
#define lson(x) (x<<1)
#define rson(x) (x<<1|1)
int n,t,tx,ty;
int mpl[N],mpr[N];
struct line{
    mutable int lx,rx,ly,ry;
    line(int _lx = 0,int _rx = 0,int _ly = 0,int _ry = 0){lx = _lx,rx = _rx,ly = _ly,ry = _ry;}
};bool operator<(line n1,line n2){return n1.rx < n2.rx;}set<line> st;
int dist(ll x,ll y){return (int)sqrt(x*x+y*y);}
namespace segment_tree{
    struct node{int lq,rq,val;}tree[M<<3];
    void build(int x,int lq,int rq){node &now = tree[x];now.lq = lq,now.rq = rq,now.val = INF;if(lq == rq)return ;
        int mid = lq + (rq - lq >> 1);build(lson(x),lq,mid),build(rson(x),mid+1,rq);
    }
    void update(int x,int pos,int val){node &now = tree[x];if(now.lq == now.rq){now.val = val;return ;}
        update(tree[lson(x)].rq >= pos?lson(x):rson(x),pos,val);
        now.val = min(tree[lson(x)].val,tree[rson(x)].val);
    }
}using namespace segment_tree;
struct all{int s,x,y;}s[M];
set<int> gr;
void turn_l(line now,line base){int newy = (now.ly > ty?max(base.ry,ty):now.ly);
    update(1,mpl[now.lx],abs(now.lx-tx)+dist(now.lx,newy)+abs(newy-ty));
}
void turn_r(line now,line base){int newy = (now.ry < ty?min(base.ly,ty):now.ry);
    update(1,mpr[now.rx],abs(now.rx-tx)+dist(now.rx,newy)+abs(newy-ty));
}

// 主函数
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n >> t >> tx >> ty;gr.insert(ty);
    st.insert(line(INF,INF,INF,INF));st.insert(line(-INF,-INF,-INF,-INF));
    build(1,1,(n<<1));
    for(int i = 1;i <= n;++i)cin >> s[i].s >> s[i].x >> s[i].y,mpl[s[i].x] = (i<<1)-1,mpr[s[i].x] = (i<<1);
    int pos = 1;
    for(int tm = 0;tm < t;++tm){
        while(pos <= n && s[pos].s <= tm){
            int sx = s[pos].x,sy = s[pos].y;
            set<line>::iterator it,tmp;
            int lx = sx,ly = sy,rx = sx,ry = sy;
            // 删除左右区间
            while(it = st.lower_bound(line(0,sx)),it != st.end()){
                if(it->lx < sx || (it->ly < sy)){
                    lx = min(lx,it->lx),ly = min(ly,it->ly),rx = max(rx,it->rx),ry = max(ry,it->ry);
                    gr.erase(it->ry);
                    update(1,mpl[it->lx],INF),update(1,mpr[it->rx],INF);
                    st.erase(it);
                }else break;
            }
            while(it = st.lower_bound(line(0,sx)),it != st.begin()){--it;
                if(it->ry > sy){
                    lx = min(lx,it->lx),ly = min(ly,it->ly),rx = max(rx,it->rx),ry = max(ry,it->ry);
                    gr.erase(it->ry);
                    update(1,mpl[it->lx],INF),update(1,mpr[it->rx],INF);
                    st.erase(it);
                }else break;
            }
            // 加入新的区间
            it = st.insert(line(lx,rx,ly,ry)).first;gr.insert(ry);
            tmp = it,--tmp;turn_l(*it,*tmp);if(tmp->lx != -INF)turn_r(*tmp,*it);
            tmp = it,++tmp;turn_r(*it,*tmp);if(tmp->lx != INF)turn_l(*tmp,*it);
            ++pos;
        }
        // 对从 x 出发做特殊处理
        auto it = st.upper_bound(line(0,tx));
        int minn = INF;
        if(it->lx > tx){// 不能有交
            int newy = (it->ly > ty?*(--gr.lower_bound(it->ly)):it->ly);
            minn = dist(tx,newy) + abs(newy-ty);
        }
        cout << min(tree[1].val,minn) << '\n';
    }
    return 0;
}
```
