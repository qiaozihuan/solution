并不困难的 ds。

---

动态维护 $a_i$ 数组表示从 $i$ 出发能直达的最近的城市，容易发现 $a$ 数组始终不减且对于任意 $j \ge a_i$，都存在 $i$ 到 $j$ 的直达路线。

$1$ 操作等价于 $[l,r]$ 区间的 $a$ 对 $r+1$ 取最大值，可以通过二分找到要赋值的区间转化为区间赋值，会好处理许多。

$2$ 操作可以先二分出满足 $a_{pos} \ge r$ 的最小 $pos$。如果 $pos > l$ 则表示存在 $l \rightarrow r$ 的直达线路。否则在 $(p_{a_{pos}}-p_{pos}),(p_{a_{pos+1}}-p_{pos+1}),\cdots,(p_{a_l}-p_l)$ 里取一个最小值输出。注意可能要考虑 $(pos-1) \rightarrow r$ 的直通车。输出 $-1$ 的情况只需要将 $p_{n+1}$ 赋值成极大值后判断输出结果是否过大即可。

用一颗朴素的线段树即可处理以上所有操作。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define N 100010
#define MAX 0x7fffffff
#define INF 0x3f3f3f3f
#define lowbit(x) (x&-x)
#define pii pair<int,int>
#define cpx complex<double>
#define poly vector<ll>
#define lson(x) (x<<1)
#define rson(x) (x<<1|1)
int p[N],T,n,q;
namespace segment_tree{
    struct node{int lq,rq,tag,val,minn;}tree[N<<2];
    void push_down(int x){node &now = tree[x];if(now.lq == now.rq || now.tag == -1)return ;
        node &lson = tree[lson(x)],&rson = tree[rson(x)];
        lson.tag = now.tag,rson.tag = now.tag;lson.val = now.tag,rson.val = now.tag;
        lson.minn = p[lson.val] - p[lson.rq],rson.minn = p[rson.val] - p[rson.rq];
        now.tag = -1;
    }
    void build(int x,int lq,int rq){node &now = tree[x];now.lq = lq,now.rq = rq,now.tag = -1;
        if(lq == rq){now.val = lq + 1,now.minn = p[rq+1]-p[rq];return ;}int mid = lq + (rq - lq >> 1);
        build(lson(x),lq,mid),build(rson(x),mid+1,rq);
        now.val = tree[rson(x)].val,now.minn = min(tree[lson(x)].minn,tree[rson(x)].minn);
    }// 二分查找 第一个大于等于 val 的值
    int lowb(int x,int val){node &now = tree[x];if(now.lq == now.rq)return now.lq;push_down(x);
        node &lson = tree[lson(x)];return lowb(lson.val >= val?lson(x):rson(x),val);
    }
    void assign(int x,int lq,int rq,int val){node &now = tree[x];
        if(lq <= now.lq && now.rq <= rq){now.tag = now.val = val,now.minn = p[val] - p[now.rq];return ;}
        if(lq > now.rq || now.lq > rq)return ;
        push_down(x);assign(lson(x),lq,rq,val),assign(rson(x),lq,rq,val);
        now.val = tree[rson(x)].val,now.minn = min(tree[lson(x)].minn,tree[rson(x)].minn);
    }
    int query(int x,int lq,int rq){node &now = tree[x];
        if(lq <= now.lq && now.rq <= rq)return now.minn;
        if(lq > now.rq || now.lq > rq)return MAX;
        push_down(x);
        return min(query(lson(x),lq,rq),query(rson(x),lq,rq));
    }
}using namespace segment_tree;

// 主函数
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> T;
    while(T--){cin >> n >> q;for(int i = 1;i <= n;++i)cin >> p[i];p[n+1] = MAX;build(1,1,n);
        while(q--){int op,l,r;cin >> op >> l >> r;
            if(op == 1){
                int pos = lowb(1,r+1);if(l <= pos-1)assign(1,l,pos-1,r+1);
            }else{int pos = lowb(1,r);if(pos > l){cout << p[r]-p[l] << '\n';continue;}
                int ans = query(1,pos,l);
                if(pos != 1)ans = min(ans,p[r]-p[pos-1]);
                if(ans >= INF)cout << "-1\n";else cout << ans << '\n';
            }
        }
    }
    return 0;
}
```

~~后记：同学场上用分块写这题忘记下传 tag 喜提 0pts，不望周知。~~
