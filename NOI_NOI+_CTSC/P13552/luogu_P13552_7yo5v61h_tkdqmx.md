先观察数据范围，$10^6$ 还是位运算题目，大致得出复杂度在 $O(n\log V)$ 左右。

但是拆位后，如果先加后按位与，答案会受进位影响，那有没有办法先与后加呢？

发现 $(a\ \text{and}\ b)+c\geq c \geq (a+b)\ \text{and}\ c$，所以遇到 $(a+b)\ \text{and}\ c$ 的情况一定能进行替换。

那题目就被简化为：将 $n$ 个数划分为 $k$ 个不交集合，使得各集合按位与后的求和最大。

于是我们就可以进行拆位，每次让当前位的答案最大就可以了，设有 $cnt$ 个数当前位为 $1$。

当 $cnt<k$ 时，显然应当让当前位为 $1$ 的全部独立划分为一个集合。

所以可以直接让答案加上这些数，并把这些数删去，变成集合和 $k$ 都更小的子问题。

当 $cnt\geq k$ 时，如果当前位全为 $1$，那不管怎么划分这一位答案都相同，直接加上就行了。

否则，我们一定要将这一位的所有 $0$ 并在一起才最优，这一位就只能贡献 $k-1$ 个 $1$。

然后用 `vector` 模拟实现上述过程即可。

注意在 $cnt\geq k$ 的时候要将当前位的 $1$ 抹去，否则会在后续 $cnt<k$ 时重复统计贡献。

```cpp
#include<bits/stdc++.h>
using namespace std;
long long t,n,k,ans;
void solve(){
	cin>>n>>k,ans=0;vector<int> v(n,0);
	for(auto &x:v)  cin>>x;
	for(int i=29;i>=0;i--){
		vector<int> tmp(0,0);
		int cnt=0,now=(1<<30)-1;
		for(auto x:v)  cnt+=(x>>i&1);
		if(cnt<k){
			for(auto x:v){
				if(x>>i&1)  ans+=x,k--;
				else  tmp.push_back(x);
			}
			v=tmp;
		}
		else{
			for(auto x:v){
				if(!(x>>i&1))  now&=x;
				else  tmp.push_back(x^(1<<i));
			}
			v=tmp,ans+=(1<<i)*(k-1);
			if(now==(1<<30)-1)  ans+=(1<<i);
			else  v.push_back(now);
		}
	}
	return cout<<ans<<"\n",void();
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr),cout.tie(nullptr);
	cin>>t;while(t--)  solve();
}
```
