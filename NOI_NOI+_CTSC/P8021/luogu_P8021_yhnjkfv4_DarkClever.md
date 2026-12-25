题意很清楚了 ( •̀ ω •́ )✧，但是有一点需要注意，这里的强盗活动的是时间段而非时间点。

容易发现，有每个时间段只能拦截一个强盗的限制，所以我们为了尽可能的拦截强盗，我们应该让强盗尽可能的在不同的时间段出现，因为如果多个强盗在同一个时间段出现，保安就只能拦截一个强盗了 `(*>﹏<*)′。

强盗应该尽可能的在不同时间段出现，并且每个强盗都有抢走的钱数 $c_i$，不难想到二分图最大权匹配，这时，在匈牙利算法和费用流中，我们肯定会选择时间上更加优秀的后者 o((>ω< ))o。

进行网络流建图时，我们可以使用较为经典的方法。即从原点向每个强盗连一条流量为 $1$，费用为 $0$ 的边，强盗向他回去抢劫的时间段连一条流量为 $1$，费用为 $c_i$ 的边，每个时间段向汇点连一条流量为 $1$，费用为 $0$ 的边，然后跑一遍最大费用最大流即可( •̀ ω •́ )✧。

然鹅 Σ(っ °Д °;)っ，这种方法会连出 $n\times m$ 条边（此处的 $m$ 表示 $a_i,b_i$ 的值域），显然是时间空间双开花的（＞人＜；），考虑优化建图。

注意到我们是进行区间连边，而我们恰好有一个处理区间问题的好手，线段树╰(*°▽°*)╯！

首先，介是刚刚那幅图的右半部分：

![](https://cdn.luogu.com.cn/upload/image_hosting/quxp2u39.png)

我们将要对那排代表时间段的点点建一颗线段树。

那怎么建呢？我们可以考虑以这几个节点为叶子节点，建一颗线段树，其中，每个父节点会向子节点连一条流量为 $+\infty$，费用为 $0$ 的边。

![](https://cdn.luogu.com.cn/upload/image_hosting/cut2l75r.png)

然后，我们就建好了一颗线段树╰(*°▽°*)╯，如图，绿色的为代表单个时间段的叶子节点，红色的为线段树上其他的点。

那么，假设我们此时有一个强盗连向时间段 $[1,4]$ 的话，我们就要这样连，就跟线段树上的操作一样，就可以啦。

![](https://cdn.luogu.com.cn/upload/image_hosting/ovosm9bp.png)

这样，每个强盗最多会多出 $O(\log m)$ 条边，然后，我们会发现自己的程序跑的飞起，就能愉快的 A 了这道题 ( •̀ ω •́ )！

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int N = 320000;
const int M = 320000;
const int INF = 0x3f3f3f3f;

int n,m,ds,s,t;
struct wll{//网络流模板
    int tot = 1, lnk[N], cur[N], ter[M], nxt[M], cap[M];
	int dis[N];
    int cost[M], ret; 
    bool vis[N];

    void add(int u, int v, int w, int c) { 
        ter[++tot] = v, nxt[tot] = lnk[u], lnk[u] = tot, cap[tot] = w, cost[tot] = c;
    }

    void addedge(int u, int v, int w, int c) { 
		// cerr<<u<<" "<<v<<" "<<"“"<<to_string(w)+"-"+to_string(c)<<"”"<<endl;
        add(u, v, w, c), add(v, u, 0, -c);
    }

    bool spfa(int s, int t) {
        memset(dis, 0x3f, sizeof(dis));
        memcpy(cur, lnk, sizeof(lnk));
        std::queue<int> q;
        q.push(s), dis[s] = 0, vis[s] = true;
        while (!q.empty()) {
            int u = q.front();
            q.pop(), vis[u] = false;
            for (int i = lnk[u]; i; i = nxt[i]) {
                int v = ter[i];
                if (cap[i] && dis[v] > dis[u] + cost[i]) { 
                    dis[v] = dis[u] + cost[i];
                    if (!vis[v]) q.push(v), vis[v] = true;
                }
            }
        }
        return dis[t] != INF;
    }

    int dfs(int u, int t, int flow) {
        if (u == t) return flow;
        vis[u] = true;
        int ans = 0;
        for (int &i = cur[u]; i && ans < flow; i = nxt[i]) {
            int v = ter[i];
            if (!vis[v] && cap[i] && dis[v] == dis[u] + cost[i]) {
                int x = dfs(v, t, std::min(cap[i], flow - ans));
                if (x) {
                    ret += (int)x * cost[i];
                    cap[i] -= x, cap[i ^ 1] += x, ans += x;
                }
            }
        }
        vis[u] = false;
        return ans;
    }

    int mcmf(int s, int t) {
        int ans = 0;
        while (spfa(s, t)) {
            int x;
            while ((x = dfs(s, t, INF))) ans += x;
        }
        return ans;
    }
} dc;
struct xds{
	struct node{
		int l,r;
		int lson,rson;
	}a[N*4];
	int build(int l,int r){//如同线段树的建树过程
		if(l == r){//如果 l = r 时，是叶子节点，此时这个点可以直接返回原来时间段所对应的点，不需要建更多的点
			a[l].l = l,a[l].r = r;
			return l;
		}
		int wAi = ++ds;//新增一个点
		int mid = (l+r)/2;
		a[wAi].l = l,a[wAi].r = r;
		a[wAi].lson = build(l,mid),a[wAi].rson = build(mid+1,r);
		dc.addedge(wAi,a[wAi].lson,INF,0);
		dc.addedge(wAi,a[wAi].rson,INF,0);
		return wAi;
	}
	inline void addfrom(int u,int v,ll w,int l,int r){
		if(l<=a[v].l && a[v].r<=r){//如果在区间内，直接挂到节点上
			dc.addedge(u,v,1,-w);//由于直接套的模板，懒得写最大费用，所以可以取负数
			return;
		}else if(l>a[v].r || r<a[v].l){
			return;
		}else{
			addfrom(u,a[v].lson,w,l,r);
			addfrom(u,a[v].rson,w,l,r);
			return;
		}
	}
}out;

int rt_out;
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	int tims = 5001;//时间段的个数（这里直接设置到O(max(bi))）
	s = tims+1;//源点
	t = tims+2;//汇点
	ds = tims+2;//当前点的数量（方便建树）
	for(int i=1;i<=tims;i++){
		dc.addedge(i,t,1,0);
	}
	rt_out = out.build(1,n);
	for(int i=1;i<=n;i++){
		int a,b,c;
		cin>>a>>b>>c;
		ds++;
		dc.addedge(s,ds,1,0);
		out.addfrom(ds,rt_out,c,a,b-1);//因为是时间段，所以要 -1
	}
	dc.mcmf(s,t);
	cout<<-dc.ret<<endl;//如果写的最小费用，记得取反:)
	return 0;
}
```
