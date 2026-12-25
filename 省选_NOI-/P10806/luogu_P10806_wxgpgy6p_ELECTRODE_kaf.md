二分射程作为答案。

判断某个射程是否合法时，贪心地构造一组洒水器方向的方案。

从左到右依次考虑每个洒水器，如果该洒水器的左侧有花朵尚未被浇灌，那么把当前洒水器的方向设为 $L$，否则设为 $R$。

如果当前未被浇灌的花朵中位置最靠左的一朵与当前洒水器的距离超过当前射程则无解。

维护已被浇灌的花朵中位置最靠右的一朵的位置，每次将一个洒水器的方向设为 $R$ 时向右推进。

遍历完所有洒水器后，若仍有花朵未被浇灌也无解。

如果两个方向为 $L$ 的洒水器所浇灌的花朵相同，那么靠左的那个是没有意义的，因此将其方向修改成 $R$。

同理，如果一个方向为 $L$ 的洒水器所浇灌的所有花朵都可以被前后的洒水器浇灌到，那么它也是无意义的，改 $R$。

为了避免反复修改洒水器的方向，维护每个洒水器是否翻转，最后从后往前遍历修改即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(i,x,y) for(ll i=(x);i<=(y);i++)
#define db double
#define pb push_back
#define pause system("pause")
#define fir first
#define sec second
#define ls(x) x<<1
#define rs(x) x<<1|1
#define IL inline
#define pll pair<ll,ll>

const ll N = 1e5+10;
ll n, m, s[N], sp[N], f[N], ans = -1;
bool b[N];
string plan;

bool check(ll k) {
	string newplan = "";
	ll j = 1;

	rep(i,1,n) {
		if(j <= m && f[j] < s[i]) {
			if(f[j] < s[i] - k) return 0;

			sp[i] = f[j];

			while(j <= m && f[j] <= s[i]) j++;

			if(newplan.back() == 'L' && sp[i - 1] >= s[i] - k) {
				b[i-1] = 1;

				while(j <= m && f[j] <= s[i - 1] + k) j ++;
			}

			newplan+='L';
		} else {
			while(j <= m && f[j] <= s[i] + k) j ++;

			newplan+='R';
		}
	}

	if(j <= m) return 0;

	for(ll i = n; i >= 1; i --) {
		if(b[i]) {
			b[i] = b[i - 1] = 0;
			newplan[i - 1] = 'R';
		}
	}

	plan=newplan;
	return 1;
}

void bs(ll l,ll r) {
	if(l>r)return;

	ll mid = l + r >> 1;

	if(check(mid)) {
		ans=mid;
		bs(l,mid-1);
	} else bs(mid+1,r);
}

signed main() {

	cin>>n>>m;

	rep(i,1,n) cin>>s[i];

	rep(i,1,m) cin>>f[i];

	bs(0,1e9);
	cout<<ans<<'\n';

	if(ans != -1) cout<<plan;
}
```
