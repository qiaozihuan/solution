别的题解为啥都说什么线段树，什么双半群构造，感觉完全不需要想那么复杂啊，看见这种区间执行操作题直接分块。场切了，套路题。

---

题解过程中只考虑左到右走的路线，对于从右到左，和把输入反过来是一样的。

先把所有的限制的 $R$ 都减 $1$，所有的时间减去所在位置的下标。之后你会发现，消耗 $1$ 时间走一条路变成了无消耗。

于是题目变成了“做一个连续段的操作”的题了。

操作是：若当前时间小于当前的 $L_i-i$，那就抬到 $L_i-i$；若大于 $R_i-i$ 就降到 $R_i-i$。

“做一个连续段的操作”的题的经典套路就是分块。

散块自然好处理，我们思考整块对我们的时间戳的贡献是什么。

如果这个块的所有 $[L_i-i,R_i-i]$ 交非空（后称之为状态 $0$）：初始时间若小于 $\max L_i-i$，就抬到 $\max L_i-i$；初始时间 $t$ 若大于 $\min R_i-i$，就会被降到 $\min R_i-i$，同时计算答案增加 $t-(\min R_i-i)$。

否则，我们可以证明：不管在执行这个块之前的初始时间是多少，都会在最后把时间设置为一个固定值，同时存在固定的基础开销，若初始时间 $t$ 大于一个 $R$，还会产生 $t-R$ 的开销。（后称之为状态 $1$。）

上一段如果无法理解也没关系，我们看看我们如何 `build`。`build` 一个块是分块中最重要的部分。我们从前到后扫描一个块，考虑前面的状态再新增一个限制之后会变成什么：

1. 若之前是状态 $0$ 且新加的线段是和之前的交有交，把交更新，也就是修改 $\max L_j-j$ 和 $\min R_j-j$；
2. 若之前是状态 $0$ 且新加的线段树是在之前的交的后面，那就需要把状态该为 $1$，设置最终的到达的时间是 $L_i-i$，记录这个 $R$ 是曾经的 $\min R_j-j$；
3. 若之前是状态 $0$ 且新加的线段是在之前的交的前面，设置最终的到达的时间是 $R_i-i$，固定花费 $R_i-i-(\max L_i-i)$，$R$ 设置为 $\max L_i-i$；
4. 若之前就是状态 $1$，直接按照处理单点处理曾经标记的终点时间，并增加固定花费即可。

于是这个题就做完了，代码量不是太大的，我没怎么调就过了。

块长随便，反正时限巨大。

```cpp
#define K 150
#define block_id(x) ((x) / K)
#define block_l(x) ((x) * K)
#define block_r(x) min(n, (x + 1) * K - 1)
#define MAXN 300005
struct S {
	int t, L, R;
	ll c;
	// t = 0/1
} block_S[MAXN], block_invS[MAXN];
int n, q, l[MAXN], r[MAXN];
int data_l[MAXN], data_r[MAXN], top;
S build() {
	S s{0, -(int)INF, (int)INF, 0ll};
	for (int i = 0; i < top; i++) {
		int L = data_l[i];
		int R = data_r[i];
		if (s.t == 0) {
			if (L <= s.R && R >= s.L) {
				ckmin(s.R, R);
				ckmax(s.L, L);
			} else if (L > s.R) {
				s.t = 1;
				s.L = L;
			} else {
				s.t = 1;
				s.c = s.L - R;
				s.R = s.L;
				s.L = R;
			}
		} else {
			int t = s.L;
			ckmin(t, R);
			ckmax(t, L);
			if (s.L > t) {
				s.c += s.L - t;
			}
			s.L = t;
		}
	}
	return s;
}
void build(int bid) {
	int bl = block_l(bid), br = block_r(bid);
	top = 0;
	for (int j = bl; j <= br; j++) {
		data_l[top] = l[j] - j;
		data_r[top++] = r[j] - j;
	}
	block_S[bid] = build();
	top = 0;
	for (int j = br; j >= bl; j--) {
		data_l[top] = l[j] + j;
		data_r[top++] = r[j] + j;
	}
	block_invS[bid] = build();
}
signed main() {
	cin >> n >> q;
	n -= 2;
	for (int i = 0; i <= n; i++) {
		cin >> l[i] >> r[i];
		r[i]--;
	}
	if (n >= 0) {
		for (int i = 0; i <= n / K; i++) {
			build(i);
		}
	}
	int t, ql, qr, tl, tr;
	while (q--) {
		cin >> t;
		if (t == 1) {
			cin >> t;
			cin >> l[t - 1] >> r[t - 1];
			r[t - 1]--;
			build(block_id(t - 1));
		} else {
			cin >> ql >> tl >> qr >> tr;
			ql--;
			qr--;
			if (ql == qr) {
				if (tl <= tr) {
					cout << 0 << '\n';
				} else {
					cout << tl - tr << '\n';
				}
				continue;
			}
			bool way = 1;
			if (ql < qr) {
				tl -= ql;
				tr -= qr;
				qr--;
			} else {
				tl += ql;
				tr += qr;
				tl--;
				tr--;
				way = 0;
				ql--;
			}
			int bl = block_id(ql);
			int br = block_id(qr);
			if (bl == br) {
				ll ans = 0;
				if (way) {
					for (int i = ql; i <= qr; i++) {
						if (tl < l[i] - i) {
							tl = l[i] - i;
						} else if (tl > r[i] - i) {
							ans += tl - (r[i] - i);
							tl = r[i] - i;
						}
					}
				} else {
					for (int i = ql; i >= qr; i--) {
						if (tl < l[i] + i) {
							tl = l[i] + i;
						} else if (tl > r[i] + i) {
							ans += tl - (r[i] + i);
							tl = r[i] + i;
						}
					}
				}
				if (tl > tr) {
					ans += tl - tr;
				}
				cout << ans << '\n';
				continue;
			}
			if (way) {
				ll ans = 0;
				for (int i = ql, ed = block_r(bl); i <= ed; i++) {
					if (tl < l[i] - i) {
						tl = l[i] - i;
					} else if (tl > r[i] - i) {
						ans += tl - (r[i] - i);
						tl = r[i] - i;
					}
				}
				for (int i = bl + 1; i < br; i++) {
					if (block_S[i].t == 0) {
						if (tl < block_S[i].L) {
							tl = block_S[i].L;
						} else if (tl > block_S[i].R) {
							ans += tl - block_S[i].R;
							tl = block_S[i].R;
						}
					} else {
						if (tl > block_S[i].R) {
							ans += tl - block_S[i].R;
						}
						ans += block_S[i].c;
						tl = block_S[i].L;
					}
				}
				for (int i = block_l(br); i <= qr; i++) {
					if (tl < l[i] - i) {
						tl = l[i] - i;
					} else if (tl > r[i] - i) {
						ans += tl - (r[i] - i);
						tl = r[i] - i;
					}
				}
				if (tl > tr) {
					ans += tl - tr;
				}
				cout << ans << '\n';
			} else {
				ll ans = 0;
				for (int i = ql, ed = block_l(bl); i >= ed; i--) {
					if (tl < l[i] + i) {
						tl = l[i] + i;
					} else if (tl > r[i] + i) {
						ans += tl - (r[i] + i);
						tl = r[i] + i;
					}
				}
				for (int i = bl - 1; i > br; i--) {
					if (block_invS[i].t == 0) {
						if (tl < block_invS[i].L) {
							tl = block_invS[i].L;
						} else if (tl > block_invS[i].R) {
							ans += tl - block_invS[i].R;
							tl = block_invS[i].R;
						}
					} else {
						if (tl > block_invS[i].R) {
							ans += tl - block_invS[i].R;
						}
						ans += block_invS[i].c;
						tl = block_invS[i].L;
					}
				}
				for (int i = block_r(br); i >= qr; i--) {
					if (tl < l[i] + i) {
						tl = l[i] + i;
					} else if (tl > r[i] + i) {
						ans += tl - (r[i] + i);
						tl = r[i] + i;
					}
				}
				if (tl > tr) {
					ans += tl - tr;
				}
				cout << ans << '\n';
			}
		}
	}
	return 0;
}
```
