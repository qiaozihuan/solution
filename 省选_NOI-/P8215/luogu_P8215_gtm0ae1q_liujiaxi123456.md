### 思路：

先考虑愿不愿意：

- 首先把 $s$ 看作愿意，$t$ 看作不愿意，可以建出这样的边：

![](https://mermaid.ink/img/pako:eNpNkMtqhjAQhV9FZq2SixrNopt22W66LEIJZryAmp_8Cb2I796Y0NJZnflmzhmYAwajESSMq_kYZmVd9vza71moe1YU-p0WxUNGgxySdGl4EUyEJcIiYXH9f0AkLAZE6SCHyS4apLMec9jQbupq4bhsPbgZN-xBBqlxVH51PfT7GWw3tb8Zs_06rfHTDHJU6z10_qaVw6dFTVZtf9TirtE-Gr87kJTwGALygE-QnNOSVS0VrBVNR4SocvgC2fCSsJp3TUt5I2h15vAdr5Ky6WrCa87bilDRVWEf9eKMfUk_jK88fwCXUl9B?type=png)

然后考虑合作怎么处理：

- 令 $p_i$ 表示 $2i-1,2i$ 是否合作。

- 相当于若有一方不愿意但仍合作的代价就是 $\inf$。

![](https://mermaid.ink/img/pako:eNpNkMtuhiAQhV-FzKIrNQIqyqKbdtluumxM_hDBSyJg-DG9GN-9CGlTVme-c-aQzAGDlQo4jKv9GGbhPHp56w0K747yXN5wnj8iHOSQpE_mdrvYYsZkPyCCknFhlaIkERIJicH_zZGQ2Bylhwwmt0jg3u0qA62cFtcIx7XWg5-VVj3wIKUaxb76HnpzhrVNmHdr9e-ms_s0Ax_Feg_Tvknh1fMiJif0H3XKSOWe7G48cFK1sQT4AZ_AKcVFQJiRljVdyViVwRfwhhYlqWnXtJg2DFdnBt_x17JourqkNaVtVWLWVSGv5OKte03HjTc-fwCjUmTt?type=png)

再考虑喜欢：

- 不妨假设 1 喜欢 3。

- 相当于，若 $p_1$ 属于 $t$，且 3 属于 $s$，则 3 到 $p_1$ 有 $a$ 的代价。

- 同理，若 1 属于 $t$，且 $p_2$ 属于 $s$，则 $p_2$ 到 1 有 $b$ 的代价。

- 为了不影响视图，这里省掉了 2 和 4 的点。

![](https://mermaid.ink/img/pako:eNpNkLluhDAQhl8FTQ3I-ADWxTZJmTQpI6SVg80hgY28RjkQ7x7baBNc_cd8Y2k2aI1UwKGbzGc7COuSl7dGJ_7dkyyTtyLLrknhZXtIdy5JSEgsyalcbgEYdRfZR4b_M3JkgRTBe-A89RE5SKG3owTu7KpSmJWdRbCwhdkG3KBm1QD3UqpOrJNroNG7xxah342ZH6Q1az8A78R0925dpHDqeRS9FfNfapWWyj6ZVTvglJRxCfANvoBjQnNM66K6oIpRXNYkhW_g5JIjzChiFcMlZYzsKfzEb1FeXhgijJCaIo9RmoKSozP29Th2vPn-C4imacg?type=png)

最后跑最小割即可，给个完整的建图：

![](https://mermaid.ink/img/pako:eNpNkU9vgzAMxb8K8mEnQJA4BXLYZTtulx0npCojoUUqpEqD9gfx3RccVSUn5_eeny15gc5qAxL6i_3uzsr55O2jnZLwbkmW6WOZZc9JGcoulj6KGzGRsEgYEUb2fQARRgFsFxBFvhFOIt-JnLKIYCRIBMm-DyCCFIC7gOtxW3CY-rj9U1jgLrCHwIOAyWOk2mBo3Vu_KAFSOLlBg_RuNimMxo1q-8KyeVvwZzOaFmQotenVfPEttNMa2q5q-rR2vHc6O5_OIHt1uYXffNXKm9dBnZx6WMykjXux8-RBlg1FgFzgByTjmDOsy6opKoHsUPMUfkHyJi-YwEJUgh1QCL6m8EdDi_zQiIILzmssQhtiCkYP3rr3eHa6_voPyciHgA?type=png)]

### Code：

附上最优解代码。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;

const int Maxn = 1.5e4+5, Maxm = 6e4+5;
const ll INF = INT64_MAX/2-5;

namespace Josh_zmf {
	
	int N, M;
	int pi[Maxn], fa[Maxn], fa_e[Maxn], bj[Maxn], now = 1;
	
	namespace EDGE {
		int sz = 1, head[Maxn];
		struct Edge { int next, to; ll flow; int cost; } edge[Maxm<<1]; // flow: 剩余流量，cost: 单价
		inline void Add_edge(int u, int v, ll w, int c=0) {
			edge[++sz] = {head[u], v, w, c};
			head[u] = sz;
			edge[++sz] = {head[v], u, 0, -c};
			head[v] = sz;
		}
	} using namespace EDGE;
	
	inline void init(int u) { // 随便找一棵生成树
		bj[u] = 1;
		for(int i=head[u], v; i; i=edge[i].next) {
			v = edge[i].to;
			if(bj[v] or !edge[i].flow)	continue;
			fa[v] = u, fa_e[v] = i, init(v);
		}
	}
	
	inline int phi(int u) {
		if(bj[u] == now)	return pi[u];
		bj[u] = now, pi[u] = phi(fa[u]) + edge[fa_e[u]].cost;
		return pi[u];
	}
	
	inline int pushflow(int e) {
		static int stk[Maxn]; now++;
		for(int u=edge[e^1].to; u; u=fa[u])	bj[u] = now;
		int lca = edge[e].to;
		for(; bj[lca]!=now; lca=fa[lca])	bj[lca] = now;
		// 找到替换边（剩余流量最小的）
		ll mn = edge[e].flow; int top = 0, id = 0, type = 0;
		for(int u=edge[e^1].to; u!=lca; u=fa[u]) {
			stk[++top] = fa_e[u];
			if(edge[fa_e[u]].flow < mn) {
				mn = edge[fa_e[u]].flow, id = u, type = 1;
			}
		}
		for(int v=edge[e].to; v!=lca; v=fa[v]) {
			stk[++top] = fa_e[v]^1;
			if(edge[fa_e[v]^1].flow < mn) {
				mn = edge[fa_e[v]^1].flow, id = v, type = 2;
			}
		}
		stk[++top] = e;
		// 延环推送流量
		int cost = 0;
		for(int i=1; i<=top; i++) {
			cost += edge[stk[i]].cost*mn;
			edge[stk[i]].flow -= mn;
			edge[stk[i]^1].flow += mn;
		}
		if(!type)	return cost; // 最小的就是当前边，不用加入生成树
		// 加入树上，反转一条链的方向
		if(type == 2)	e ^= 1;
		int u = edge[e^1].to, v = edge[e].to;
		for(; v!=id; ) {
			e ^= 1, bj[u] = 0, swap(fa_e[u], e); // u 链上的信息过期
			int tmp = fa[u];
			fa[u] = v, v = u, u = tmp; // 反转方向
		}
		return cost;
	}
	
	inline pair<ll, ll> Simplex(int s, int t) {
		Add_edge(t, s, INF, -114514), init(t);
		bj[t] = ++now; ll flow = 0; int cost = 0;
		while(1) {
			bool flag = 0;
			for(int i=2; i<=sz; i++) {
				if(!edge[i].flow)	continue;
				if(edge[i].cost+phi(edge[i^1].to)-phi(edge[i].to) >= 0)	continue; // 没负环
				cost += pushflow(i), flag = 1;
			}
			if(!flag)	break;
		}
		flow = edge[sz].flow;
		return {flow, cost+flow*114514};
	}

	inline int main() {
		cin>> N>> M;
		int s = 3*N+1, t = s+1;
		for(int i=1, c, d, e; i<=2*N; i++) {
			cin>> c>> d>> e;
			Add_edge(s, i, d), Add_edge(i, t, c);
			Add_edge(i, ((i+1)^1)-1, e);
		}
		for(int i=1; i<=N; i++) {
			Add_edge(2*N+i, 2*i-1, INF), Add_edge(2*N+i, 2*i, INF);
		}
		for(int i=1, x, y, a, b; i<=M; i++) {
			cin>> x>> y>> a>> b;
			Add_edge(y, 2*N+(x+1)/2, a), Add_edge(2*N+(y+1)/2, x, b);
		}
		cout<< Simplex(s, t).first<< '\n';
		return 0;
	}

} bool ED;

signed main() {
	Josh_zmf::main();
	cerr<< "Static Memory:: "<< (int)(abs(&ST-&ED)/1024./1024)<< "MB\n";
	return 0;
}

```
