操作可逆，所以题目转化为将 $a,b$ 全都操作为 $c$。

考虑这个 $c$ 怎么取，注意到题目名字中有 Sort，不妨取 $c$ 为 $a,b$ 排序后的数组，即 $1,2,3\dots,n$。

那如何将 $a,b$ 排序呢？平时用的排序算法并不多，于是你发现归并这个方向比较可行。

先考虑如何用操作反转有序数组，假设长度为 $n$，则操作 $[1,n],[2,n-1],[3,n-2]\dots$ 即可。

所以合并两个数组（前提两个数组已经有序，这个可以分治求解），如果两个数组的值域不交，则可以直接通过上面操作简单实现。

否则你发先可以把不相交的部分单独拿出来，继续分治合并。

:::success[代码]{open}
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 5e3 + 5;
int n, a[N];
vector<pair<int, int>> ans1, ans2;
void rev(int l, int r)
{
    for(int i = l, j = r; i < j; i++, j--)
    {
        swap(a[i], a[j]);
        ans1.push_back({i, j});
    }
    return;
}
void merge(int l, int r)
{
    int mid = l;
    while(mid < r && a[mid] <= a[mid + 1]) mid++;
    if(mid == r) return;
    int len = mid - l + 1, i = l, j = mid + 1;
    while(len--)
    {
        if(j > r || a[i] <= a[j]) i++;
        else j++;
    }
    rev(i, mid), rev(mid + 1, j - 1), rev(i, j - 1);
    merge(l, mid), merge(mid + 1, r);
    return;
}
void solve(int l, int r)
{
    if(l == r) return;
    int mid = l + r >> 1;
    solve(l, mid), solve(mid + 1, r);
    merge(l, r);
    return;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
    cin >> n;
    for(int i = 1; i <= n; i++) cin >> a[i];
    solve(1, n);
    ans2 = ans1;
    ans1.clear();
    for(int i = 1; i <= n; i++) cin >> a[i];
    solve(1, n);
    reverse(ans1.begin(), ans1.end());
    cout << ans1.size() + ans2.size() << "\n";
    for(auto [l, r] : ans2) cout << l << " " << r << "\n";
    for(auto [l, r] : ans1) cout << l << " " << r << "\n";
    return 0;
} 
```
:::
