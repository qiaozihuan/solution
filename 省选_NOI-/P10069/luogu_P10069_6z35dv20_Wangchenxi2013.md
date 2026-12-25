[题目传送门](https://www.luogu.com.cn/problem/P10069)
## 思路
分类讨论。

对于 $|T|$ 的值为一时，发现只要 $S$ 中存在这个字符，就不可能完成了，否则不用操作。

对于 $|T|$ 的值为二时，若 $|T|$ 的两个字符是相同的，那么先判无解，即就算是最好操作情况也会出现 $T$，否则一次可以破坏一个，答案为个数。如果不同，那么一次可以破坏一个，答案为个数。

对于 $|T|$ 的值为三时，若它不是回文的，则一次破坏一个，答案为个数。若是回文但三个字符并不全相同的情况，一次可以同时破坏两个，答案为 $\frac{sum+1}{2}$，$sum$ 为个数。

若三个字符都是相同的，那么先判无解，然后将需要操作的位置放进堆里，依次进行操作即可。

## 代码
```c++
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+10;
string s,t;
void slove0(){
	vector<int> v;
	int now=0;
	for(char c:s){
		if(c=='0'){
			now++;
		}
		if(c=='1'){
			v.push_back(now);
			now=0;
		}
	}
	v.push_back(now);
	priority_queue<int> need,in;
	for(int l:v){
		if(l>=3){
			int tmp=l-2;
			for(int i=1;i<=tmp/2;i++)need.push(2);
			if(tmp%2)need.push(1);
		}
		else{
			int tmp=2-l;
			for(int i=1;i<=tmp/2;i++)in.push(2);
			if(tmp%2)in.push(1);
		}
	}
	int ans=0;
	while(need.size()&&in.size()){
		int u=need.top();need.pop();
		int v=in.top();in.pop();
		int tmp=min(u,v);
		u-=tmp;v-=tmp;
		ans++;
		if(u)need.push(u);
		if(v)in.push(v);
	}
	cout<<ans<<"\n";
}
void slove1(){
	for(char &c :s){
		if(c=='1'){
			c='0';
		}
		else if(c=='0'){
			c='1';
		}
	} 
	return slove0();
}
void work(){
	cin>>s>>t;
	s=" "+s;
	t=" "+t;
	if(s.size()<t.size()){
		cout<<0<<"\n";return;
	}
	int sum=0,tot1=0,tot0=0,tot2=0,tot3=0;
	for(int i=1;i+t.size()-2<s.size();i++){
		if(s[i-1]=='0'&&s[i]=='1')tot3++;
		for(int j=1;j<t.size();j++){
			if(s[i+j-1]!=t[j])break;
			if(j==t.size()-1)sum++;
			if(j==t.size()-1&&i>=2&&s[i-1]==s[i])tot2++;
		}
	}
	for(int i=1;i<s.size();i++){
		if(s[i]=='0')tot0++;
		else tot1++;
	}
	tot3++;
	if(t.size()==2){
		if(t[1]=='1')swap(tot1,tot0);
		if(tot0!=0)cout<<-1<<"\n";
		else cout<<0<<"\n";
		return;
	}
	if(t.size()==3){
		if(t[1]==t[2]){
			if(t[1]=='1')swap(tot1,tot0);
			if(tot1>=(s.size()-1)/2)cout<<sum<<"\n";
			else cout<<-1<<"\n";
		}
		else cout<<sum<<"\n";
		return;
	}
	if(t[1]!=t[3]){
		cout<<sum<<"\n";
		return;
	}
	if(t[1]==t[3]&&t[1]!=t[2]){
		cout<<(sum+1)/2<<"\n";
		return;
	}
	if(t[1]=='1')swap(tot1,tot0);
	if(tot1<(s.size()-1)/3){
		cout<<-1<<"\n";return;
	}
	if(t[1]=='1')slove1();
	if(t[1]=='0')slove0();
}
signed main(){
    work();
}
```
