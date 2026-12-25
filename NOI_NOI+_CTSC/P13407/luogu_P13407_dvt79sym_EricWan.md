并不复杂的小常数做法。目前最优解，使用科技可以使得两个测试点加起来需要 114ms，空间固定不到 1MB，[提交记录](https://www.luogu.com.cn/record/236886646)。不使用科技优化也能跑到 365ms，[提交记录](https://www.luogu.com.cn/record/236883989)。

定义 $n=|S|$，把代价拆开，必定有固定的印刷代价，弹栈代价等于压栈代价，我们的答案就是 $n+2p$，$p$ 是压栈次数。

先瞎贪一下，如果栈空，我们必定需要压然后立即打；如果栈顶是需要的元素，我们直接打；如果栈顶下面是需要的元素，必定弹然后打，最优性读者自证；如果栈顶下面的下面是需要的元素，我们可以弹两次再打或者压完打。

容易发现，最后一种情况有两种可能最优的决策，然后不能贪了，我们继续观察发现这个栈必定有一个长度为三的循环节，三个元素循环，上一步的栈顶还是固定的，因此我们只需要通过存储上一位留下的栈的大小和栈顶下面的元素即可。

然后按照刚才的思路 DP。状态中需要记录当前处理到的字符位置，当前栈的大小（必定不大于字符位置），栈顶下面的元素（只有两种），共 $n^2$ 个状态。每次可能由两个或一个位置转移来，第一维可以滚动，常数小。

:::success[代码]
仅主体部分，删除快读等。中间的科技由 DeepSeek 辅助完成，让代码常数变小。

```cpp
template<typename T1, typename T2>
T1 &ckmin(T1 &a, const T2 &b) { if (b < a) { a = b; } return a; }
#include <immintrin.h> // AVX2

void optimize_loop_avx2(short* new0, short* old0, short i) {
    if (i <= 0) return;

    short j = 0;

    // 处理前几个元素，确保后续AVX访问不会越界
    while (j < 3 && j < i) {
        new0[j + 1] = (old0[j] + 1 < old0[j + 3]) ? (old0[j] + 1) : old0[j + 3];
        j++;
    }

    // AVX2处理主体部分，每次处理16个short
    for (; j <= i - 16 && j <= i - 3; j += 16) {
        // 加载old0[j]到old0[j+15]
        __m256i old_j = _mm256_loadu_si256((__m256i*)(old0 + j));

        // 加载old0[j+3]到old0[j+18]
        __m256i old_j3 = _mm256_loadu_si256((__m256i*)(old0 + j + 3));

        // old0[j] + 1
        __m256i old_plus_one = _mm256_add_epi16(old_j, _mm256_set1_epi16(1));

        // min(old0[j] + 1, old0[j + 3])
        __m256i result = _mm256_min_epi16(old_plus_one, old_j3);

        // 存储到new0[j+1]到new0[j+16]
        _mm256_storeu_si256((__m256i*)(new0 + j + 1), result);
    }

    // 处理最后剩余的元素
    for (; j < i; ++j) {
        new0[j + 1] = (old0[j] + 1 < old0[j + 3]) ? (old0[j] + 1) : old0[j + 3];
    }
}
#define int short
string s;
short n, ans;
struct {
	short data[2][2][8192];
	short o;
	void change() {
		memset(data[o], 0x3f, sizeof(data[o]));
		o = 1 - o;
		data[o][0][0] = data[o][1][0] = min(data[o][0][0], data[o][1][0]);
	}
	short (&old())[2][8192] {
		return data[o];
	};
	short (&newnewnew())[2][8192] {
		return data[1 - o];
	};
} dp; // 滚动树组
#define new newnewnew()
#define old old()
signed main() {
	dp.o = 0;
	short CCC = 0;
	multiple_cases(T) {
		cin >> s;
		for (char &i : s) {
			i -= 'A';
		}
		short n = s.size();
		s = ' ' + s;
		dp.new[0][0] = dp.new[1][0] = 0;
		for (short i = 1; i <= n; i++) {
			dp.change();
			if (i == 1) {
				dp.new[1][1] = dp.new[0][1] = 1;
				continue;
			}
			if (s[i] == s[i - 1]) {
				dp.o = 1 - dp.o;
				continue;
			}
			// 深度-1
			// 深度-2 或者 深度+1,值+1
			short *new1 = dp.new[1];
			short *new0 = dp.new[0];
			short *old1 = dp.old[1];
			short *old0 = dp.old[0];
			if (s[i] != (s[i - 1] + 1) % 3) {
				swap(new1, new0);
				swap(old1, old0);
			}
			// old1 new1 代表再删一个元素直接打印即可的情况
			memcpy(new1, old1 + 1, i << 1);
			// old0 new0 代表题解中那个需要分两类转移的情况
			// 你可以选择压一个新元素，代价为 1，栈的高度加 1，new0[j + 1] = old0[j] + 1
			// 你也可以选择弹两个元素，无代价，栈的高度减 2，new0[j + 1] = old0[j + 3]
			optimize_loop_avx2(new0, old0, i);
			// 本函数由 DeepSeek 完成，使用 m256 并行计算优化下面注释中的循环，与下面的循环等价
			// for (int j = 0; j < i; ++j) {
			// 	new0[j + 1] = min<short>(old0[j] + 1, old0[j + 3]);
			// }
			new0[0] = new1[0] = 0x3f3f;
			ckmin(new1[1], old0[0] + 1);
			ckmin(new0[1], old0[0] + 1);
			ckmin(new1[1], new0[1]);
			ckmin(new0[1], new1[1]);
		}
		short ans = 0x3f3f;
		for (short i = 0; i <= n; i++) {
			ckmin(ans, dp.new[1][i]);
			ckmin(ans, dp.new[0][i]);
		}
		cout << "Case #" << ++CCC << ": " << ans * 2 + n << '\n';
	}
	return 0;
}
```

不要抄题解哦。
:::

使用 `m512` 继续优化似乎变得更慢了？
