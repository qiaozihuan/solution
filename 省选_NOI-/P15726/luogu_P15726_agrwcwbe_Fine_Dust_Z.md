~~大神呐，你们代码这么短？？？~~

我们考虑先贪心了，从前往后遍历，把所有左括号的权值扔到一个大根堆里，遇到右括号时取堆中最大值，如果两者之和大于 $0$ 计入答案，取出堆顶元素。

:::warning[hack]
```
3
())
100 -90 0
```
:::

坏蛋了有黑客，那么我们可以在遇到右括号时取堆中最大值两者之和小于 $0$ 时考虑替换右括号，找到最小的使用过的右括替换后是否价值更高，需要另外一个堆。

:::warning[hack]
```
4
()()
100 -90 10 20
```
:::

还有第二关，只需要在增加和替换时选择更有的即可。

:::info
如果两者的贡献相同，我们优先选择增加。
:::

:::success[code]
```cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int N=3e5+10;

int n,c[N],ans;
string s;

signed main() {
    ios_base::sync_with_stdio(false);
    cin.tie(NULL),cout.tie(NULL);
    
    cin>>n>>s;s=" "+s;
    priority_queue<int> q,q2;
    
    for(int i=1;i<=n;i++){
    	cin>>c[i];
    	if(s[i]=='(')q.push(c[i]);
		else{
			bool flag1=false,flag2=false;
			if(!q.empty()&&q.top()+c[i]>0)flag1=true;
			if(!q2.empty()&&c[i]+q2.top()>0)flag2=true;
			if(flag1&&flag2){
				int cnt1=q.top()+c[i],cnt2=c[i]+q2.top();
				if(cnt2>cnt1){
					ans+=cnt2;
					q2.pop(),q2.push(-c[i]);
				}
				else{
					ans+=cnt1;
					q2.push(-c[i]);
					q.pop();
				}
			}
			else if(flag1){
				int cnt1=q.top()+c[i];
				ans+=cnt1;
				q2.push(-c[i]);
				q.pop();
			}
			else if(flag2){
				int cnt2=c[i]+q2.top();
				ans+=cnt2;
				q2.pop(),q2.push(-c[i]);
			}
		}
	}
    
    cout<<ans;
    
    return 0;
}
```
:::

后记：其实没必要开两个堆，使用一个堆会更好写，但是我写的时候饭堂了。
