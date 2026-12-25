# P10653 「ROI 2017 Day 2」存储器 题解

以此题解纪念我那逝去的晚自习。

## 思路

题意很简单，解题思路也很简单，被我一眼秒了，但是死于多测数组未清空，~~硬控我一个半小时~~。

首先，遇到连续段合并的问题，思路就是把每个连续段压缩成一个数。然后我们考虑该问题的简化版，也就是本题的前三个 `subtask`。

假设我们把原字符串 $S$ 压缩成了长为 $k$ 的数列，其中每个数表示一段片段的长度。假设存在这样的三个数 $a_i,a_{i+1},a_{i+2}$，且 $a_i$ 与 $a_{i+2}$ 对应片段是我们最终想要变成的字符，那么如果 $a_i>a_{i+1}$ 或者 $a_{i+2}>a_{i+1}$ 时，我们就可以把这三者缩成一段，于是问题变为了是否存在一种方式使得我们能够把这个数列 $a$ 最终缩成只有一个数。

首先我们有一个贪心策略，那就是能缩就缩，显然缩完之后对应片段的长度会增加，能够证明这样操作一定是不劣的。于是我们希望找到一个数据结构能够维护这样的事情，很显然，遇到连续段问题我们首先想到的是并查集，但是实际上这题无需并查集，只需要上个栈来维护就可以了。

首先，如果当前栈是空的，那么直接把当前的数压进去就行了。如果当前的栈不是空的，那么分两种情况讨论，其一是当前要压进栈的那个片段是我们最终要保留的字符，我们可以**让其与栈顶元素进行比较，如果其大于栈顶元素，那么就把栈顶元素、入栈元素以及栈顶元素底下的那个元素合并成一个新的入栈元素，然后重复上述判断，直至不符合或者栈空**。其二是当前要压进栈的不是最终要保留的元素，我们可以**让其与栈顶元素进行比较，如果栈顶元素大于该入栈元素，我们可以把栈顶元素、入栈元素以及下一个入栈元素合并成一个新的入栈元素，由于此时这个新的片段是我们想要保留的，所以直接重复第一类操作就可以了**。

不难发现这个方法有一个要求，那就是最开始的入栈元素和最后一个入栈元素必须是要保留的，解决方法也很简单，发现少了只需要在前后补个 $0$ 就可以了，并不影响整个算法的正确性。

现在我们已经拿到了前 $3$ 个 `subtask` 的分了，那么后面的怎么做呢？其实很显然，我们也可把 $T$ 串分成一段一段的，然后对于每一段直接套用前 $3$ 个 `subtask` 的做法就好了，显然如果每一段都满足的话，最终一定是可以从 $S$ 变换到 $T$ 的，于是这个题我们做完了。

最后做一下时间复杂度分析，显然每个片段从单段连入整段只会连一次，而我们可以知道片段的个数小于等于串长，于是我们便得到了一个线性算法，时间复杂度为 $O(n)$。

**警钟长鸣：十年 OI 一场空，多测数组未清空。**

## 代码

带有轻微压行，不喜勿喷。

```cpp
#include <iostream>
#include <algorithm>
#define ll int 
using namespace std;
const ll N=1e6+10;
ll TT,TTT,len,stk[N],top,now_top,cnt,qu[N],front,rear,now,tag;
string S,T;
void solve(){
	cin>>S>>T;
	len=S.size();
	now_top=front=rear=tag=top=0;
	if(S[0]!=T[0]) stk[++top]=0;
	now=cnt=1;
	for(ll i=1;i<=len;i++){
		if(i<len&&S[i]==S[i-1]) cnt++;
		if(S[i]!=S[i-1]||i==len){
			stk[++top]=cnt;
			cnt=1;
		}
	}
	if(S[len-1]!=T[len-1]) stk[++top]=0;
	cnt=1;
	for(ll i=1;i<=len;i++){
		if(i<len&&T[i]==T[i-1]) cnt++;
		if(i==len||T[i]!=T[i-1]){
			ll sum=0,td=0;
			while(sum<cnt&&now_top<top) sum+=stk[++now_top],td++;
			if(!(td&1)) sum+=stk[++now_top];
			if(sum!=cnt){cout<<"No\n";return;}
			while(1){
				ll v=stk[now];
				if(front<rear){
					bool flag=0; 
					if(tag^(now&1)) flag=1;
					else{
						if(qu[rear-1]>v&&now!=now_top){
							v=v+qu[rear-1]+stk[now+1];
							rear-=1;now++;
							flag=1;
						}
					}
					while(flag&&rear-2>=front&&v>qu[rear-1]){
						v=v+qu[rear-1]+qu[rear-2];
						rear-=2;
					}
				}
				qu[rear++]=v;
				now++;
				if(now>now_top) break;
			}
			if(qu[front]!=cnt||front+1!=rear){
				cout<<"No\n";
				return;
			} 
			front++;cnt=1;tag^=1;
		}
	}
	cout<<"Yes\n";
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0); 
	cin>>TT;
	while(TT--) solve();
	return 0;
} 
```
