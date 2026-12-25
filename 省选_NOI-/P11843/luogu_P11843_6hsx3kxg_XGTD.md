# 题解：P11843 [USACO25FEB] The Best Subsequence G

一看 $n$ 的范围再加上都是一块一块的翻转就知道肯定离散化。

现在来考虑“字典序最大”需要让第一个 0 尽量晚出现，其实就是在能填满 $k$ 位的前提下开头连续的 1 的数量最多。转化一下发现其实限制的是能在开头跳过多少个 0。

可以前缀和一下 0 和 1 的数量，二分求出最多能跳掉多少个 0，再求出这个位置之前有多少个连续的 1。这是第一部分，第二部分也就是为了满足 $k$ 位而必须全部取的那个后缀可以先用一个后缀和算好，记得要除以那段被减去的后缀原来占的位。

```cpp
/*

*/
#include<bits/stdc++.h>
#define INF 1000000000000005
#define maxn 500005
#define maxm maxn - 5
#define int long long
typedef long long ll;
using namespace std;
int n, m, q, num, dis[800005], val[800005], reg[800005], pre0[800005], pre1[800005], suf[800005];
//reg[i] = the difference array of how many regions are at the ith point
//dis for discretizing
//val = whether a point is all 1 or all  0
//pre0 and pre1 = prefix sum of number of 0s and 1s 
//suf = suffix sum of the suffix written as a binary number
pair<int, int> mod[200005];
const int P = 1e9 + 7;
struct query{
	int l, r, k;
} qu[200005];
int rem(int x){
	//2^x mod P
	if(x == 1)return 2;
	if(x == 0)return 1;
	int now = rem(x / 2) % P;
	if(x % 2){
		return now * now % P * 2 % P;
	}else{
		return now * now % P;
	}
}
int fasp(int x, int y){
	int now = 1;
	while(y){
		if(y & 1)now = now * x % P;
		x = x * x % P;
		y >>= 1;
	}
	return now;
}
signed main(){
	cin>>n>>m>>q;
	num++;
	dis[num] = 1;
	for(int i = 1; i <= m; i++){
		int l, r;
		cin>>l>>r;
		r++;
		//next block starts not at r but at r + 1
		mod[i].first = l;
		mod[i].second = r;
		num++;
		dis[num] = l;
		num++;
		dis[num] = r;
	}
	for(int i = 1; i <= q; i++){
		cin>>qu[i].l>>qu[i].r>>qu[i].k;
		qu[i].r++;
		//r is where the query STOPS which is 1 after r
		num++;
		dis[num] = qu[i].l;
		num++;
		dis[num] = qu[i].r;
	}
	num++;
	dis[num] = n + 1;
	sort(dis + 1, dis + num + 1);
	num = unique(dis + 1, dis + num + 1) - dis - 1;
	for(int i = 1; i <= m; i++){
		//discretizing
		mod[i].first = lower_bound(dis + 1, dis + num + 1, mod[i].first) - dis;
		mod[i].second = lower_bound(dis + 1, dis + num + 1, mod[i].second) - dis;
		reg[mod[i].first]++;
		reg[mod[i].second]--;
	}
	int sum = 0;
	for(int i = 1; i < num; i++){
		//like a sweeping line
		sum += reg[i];
		if(sum % 2)val[i] = 1;
		else val[i] = 0;
		pre0[i] = pre0[i - 1] + (dis[i + 1] - dis[i]) * (val[i] == 0);
		pre1[i] = pre1[i - 1] + (dis[i + 1] - dis[i]) * (val[i] == 1); 
	}
	for(int i = num - 1; i >= 1; i--){
		if(!val[i])suf[i] = suf[i + 1];
		else suf[i] = (suf[i + 1] + (rem(dis[i + 1] - dis[i]) - 1) * rem(dis[num] - dis[i + 1]) % P) % P;
		//rem(dis[i + 1] - dis[i]) is 2^(number of continuous 1s) mod P, which is one more than the
		//value of that many continuous 1s
		//now we also have to shift that left by dis[num] - dis[i + 1] digits to make room for those
		//from i + 1 to num
	}
	for(int i = 1; i <= q; i++){
		int l, r, k;
		l = qu[i].l;
		r = qu[i].r;
		k = qu[i].k;
		int posl = lower_bound(dis + 1, dis + num + 1, l) - dis;
		int posr = lower_bound(dis + 1, dis + num + 1, r) - dis;
		//posl to posr - 1 is the region, posr is where it ends
		
		
		if(pre1[posr - 1] - pre1[posl - 1] >= k){
			//enough 1s to be all 1s
			cout<<(rem(k) - 1) % P<<endl;
			continue;
		}
		
		
		int zrs = pre0[posl - 1] + (r - l) - k;
		//zrs = how many zeros we need to maximize the number of continuous 1s in the beginning
		//while still having enough digits to fill the k digit limit
		
		
		
		int st = lower_bound(pre0 + posl, pre0 + posr, zrs) - pre0;
		//at most how far right can we go without reaching too many 0s such that we wont
		//be able to have k digits
				
		int cnt1 = pre1[st] - pre1[posl - 1];	
		int ans1 = (rem(cnt1) - 1) % P;
		//cnt1 continuous 1s first
		ans1 = ans1 * rem(k - cnt1) % P;
		//make room for the later digits
		
		int ans2 = (suf[st + 1] - suf[posr] + P) % P;
		//MAJOR BUG
		//forgot to add the P i forgot this could be negative
		
		if(dis[num] - dis[posr] != (n + 1) - r)while(1)n++;
		int inv = fasp(rem(dis[num] - dis[posr]), P - 2);
		//need to divide out(shift right basically) those half that we already subtracted
		//so we divide by 2^(dis[num] - dis[posr]) 
		ans2 = ans2 * inv % P;

		cout<<(ans1 + ans2 + P) % P<<endl;
	}
	return 0;
}

```
