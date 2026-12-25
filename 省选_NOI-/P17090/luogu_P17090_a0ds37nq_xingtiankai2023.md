提供一种 $O(n\log n)$ 的在线倍增做法。
# 思路
注意到 $f$ 是单调递增的，考虑去掉所有会成为 $f$ 的数以后得剩余序列，发现他们都会成为 $b$，那么我们只需求出其中的相邻非上升对的数量。  
设 $fa_{i,0}$ 为 $i$ 右侧第一个大于 $a_i$ 的位置（若不存在即为 $n+1$），$fa_{i,j}$ 为 $i$ 的 $2^j$ 级祖先，将 $[i,fa_{i,j} - 1]$ 看作是一个块，那么我们只需要维护 $val_{i,j}$ 为块内部的相邻非上升对的数量，$fir_{i,j}/lst_{i,j}$ 为去除掉 $i$ 及其祖先以后剩余序列的首项/尾项（可能为空）。  
处理询问的时候就将 $l$ 不断往后跳并维护上一个块的尾项即可。  
细节详见代码。
```
#include<iostream>
#include<cmath>
using namespace std;
int read() {
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
const int N = 5e5 + 10,LN = 20;
int n,q,ln;
int a[N];
int sum[N];
int stack[N],top;
int fa[N][LN],fir[N][LN],lst[N][LN],val[N][LN];
int main() {
    n = read(),q = read();
    ln = log2(n);
    for (int i = 1; i <= n; i++) {
        a[i] = read();
        if (a[i - 1] >= a[i]) sum[i - 1]++;
        sum[i] = sum[i - 1];
    }
    for (int i = n; i >= 1; i--) {
        while (top && a[stack[top]] <= a[i]) top--;
        fa[i][0] = stack[top];
        stack[++top] = i;
        if (fa[i]) {
            val[i][0] = sum[fa[i][0] - 1] - sum[i];
            if (i + 1 != fa[i][0]) {
                fir[i][0] = a[i + 1];
                lst[i][0] = a[fa[i][0] - 1];
            }
        }
        for (int j = 1; j <= ln; j++) {
            fa[i][j] = fa[fa[i][j - 1]][j - 1];
            if (fa[i][j] == 0) break;
            if (fir[i][j - 1]) {
                fir[i][j] = fir[i][j - 1];
            }
            else {
                fir[i][j] = fir[fa[i][j - 1]][j - 1];
            }
            if (lst[fa[i][j - 1]][j - 1]) {
                lst[i][j] = lst[fa[i][j - 1]][j - 1];
            }
            else {
                lst[i][j] = lst[i][j - 1];
            }
            val[i][j] = val[i][j - 1] + val[fa[i][j - 1]][j - 1];
            if (lst[i][j - 1] && fir[fa[i][j - 1]][j - 1] && lst[i][j - 1] >= fir[fa[i][j - 1]][j - 1]) {
                val[i][j]++;
            }
        }
    }
    for (int i = 1; i <= q; i++) {
        int l = read(),r = read();
        int b = 0;
        int ans = 0;
        for (int j = ln; j >= 0 && l <= r; j--) {
            if (r + 1 < fa[l][j]) continue;
            if (fa[l][j] == 0) continue;
            ans += val[l][j];
            if (fir[l][j]) {
                if (b == 0 || b >= fir[l][j]) ans++;
                b = lst[l][j];
            }
            l = fa[l][j];
        }
        if (b && l + 1 <= r && b >= a[l + 1]) ans++;
        if (l + 1 <= r) ans += sum[r - 1] - sum[l];
        if (b == 0 && l + 1 <= r) ans++;
        ans++;
        cout << ans << "\n";
    }
    return 0;
}
```
