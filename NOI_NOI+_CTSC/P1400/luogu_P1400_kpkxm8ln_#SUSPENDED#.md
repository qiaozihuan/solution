楼下这么多题解了，我就发个简易版吧
### 思路
将原方程 $a^2+b^2+c^2=k(ab+bc+ca)+1$ 以 $a$ 为主元整理为一元二次方程，由**韦达定理**得：若 $(a,b,c)$ 为解，则新解为 $\boldsymbol{(b,c,k(b+c)-a)}$ 和 $\boldsymbol{(a,c,k(a+c)-b)}$。

取**初始解** $\boldsymbol{(1,k,k(k+1))}$，使用 $\text{BFS}$ 生成所有解。因数值极大，采用**字符串高精度**实现加减乘法。用有序vector记录已出现数字，**二分判重**保证 $3n$ 个数互不相同，过滤负数解后输出 $n$ 组即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int k,lim;
vector<string>vis;
queue<tuple<string,string,string>>q;

signed main(){
	cin>>k>>lim;
	string st1="1",st2=to_string(k);
	string s=st1,s2=st2;
	reverse(s.begin(),s.end());
	reverse(s2.begin(),s2.end());
	string res;
	int t=0;
	for(int i=0;i<s.size()||i<s2.size()||t;++i){
		if(i<s.size())t+=s[i]-'0';
		if(i<s2.size())t+=s2[i]-'0';
		res.push_back(t%10+'0');
		t/=10;
	}
	reverse(res.begin(),res.end());
	s=res;
	reverse(s.begin(),s.end());
	res.clear();t=0;
	for(int i=0;i<s.size()||t;++i){
		if(i<s.size())t+=(s[i]-'0')*k;
		res.push_back(t%10+'0');
		t/=10;
	}
	reverse(res.begin(),res.end());
	string st3=res;
	q.emplace(st1,st2,st3);
	vis.push_back("0");
	while(lim>0){
		auto [a,b,c]=q.front();q.pop();
		if(a[0]=='-'||b[0]=='-'||c[0]=='-')continue;
		int ok=1;
		int l=0,r=vis.size()-1;
		while(l<=r){
			int mid=l+r>>1;
			if(vis[mid]==a){ok=0;break;}
			if(vis[mid].size()!=a.size()){
				if(vis[mid].size()<a.size())l=mid+1;
				else r=mid-1;
			}else{
				if(vis[mid]<a)l=mid+1;
				else r=mid-1;
			}
		}
		if(!ok)goto ed;
		l=0,r=vis.size()-1;
		while(l<=r){
			int mid=l+r>>1;
			if(vis[mid]==b){ok=0;break;}
			if(vis[mid].size()!=b.size()){
				if(vis[mid].size()<b.size())l=mid+1;
				else r=mid-1;
			}else{
				if(vis[mid]<b)l=mid+1;
				else r=mid-1;
			}
		}
		if(!ok)goto ed;
		l=0,r=vis.size()-1;
		while(l<=r){
			int mid=l+r>>1;
			if(vis[mid]==c){ok=0;break;}
			if(vis[mid].size()!=c.size()){
				if(vis[mid].size()<c.size())l=mid+1;
				else r=mid-1;
			}else{
				if(vis[mid]<c)l=mid+1;
				else r=mid-1;
			}
		}
		if(ok){
			cout<<a<<" "<<b<<" "<<c<<"\n";
			int pos=0;
			while(pos<vis.size()){
				if(vis[pos].size()!=a.size()){
					if(vis[pos].size()>a.size())break;
				}else{
					if(vis[pos]>a)break;
				}
				pos++;
			}
			vis.insert(vis.begin()+pos,a);
			pos=0;
			while(pos<vis.size()){
				if(vis[pos].size()!=b.size()){
					if(vis[pos].size()>b.size())break;
				}else{
					if(vis[pos]>b)break;
				}
				pos++;
			}
			vis.insert(vis.begin()+pos,b);
			pos=0;
			while(pos<vis.size()){
				if(vis[pos].size()!=c.size()){
					if(vis[pos].size()>c.size())break;
				}else{
					if(vis[pos]>c)break;
				}
				pos++;
			}
			vis.insert(vis.begin()+pos,c);
			lim--;
			if(lim==0)break;
		}
		ed:
		string x=b,y=c,z=a;
		s=x,s2=y;
		reverse(s.begin(),s.end());
		reverse(s2.begin(),s2.end());
		res.clear();t=0;
		for(int i=0;i<s.size()||i<s2.size()||t;++i){
			if(i<s.size())t+=s[i]-'0';
			if(i<s2.size())t+=s2[i]-'0';
			res.push_back(t%10+'0');
			t/=10;
		}
		reverse(res.begin(),res.end());
		s=res;
		reverse(s.begin(),s.end());
		res.clear();t=0;
		for(int i=0;i<s.size()||t;++i){
			if(i<s.size())t+=(s[i]-'0')*k;
			res.push_back(t%10+'0');
			t/=10;
		}
		reverse(res.begin(),res.end());
		s=res;
		s2=z;
		reverse(s.begin(),s.end());
		reverse(s2.begin(),s2.end());
		res.clear();t=0;
		for(int i=0;i<s.size();++i){
			t=s[i]-'0'-t;
			if(i<s2.size())t-=s2[i]-'0';
			res.push_back((t+10)%10+'0');
			t=t<0;
		}
		while(res.size()>1&&res.back()=='0')res.pop_back();
		reverse(res.begin(),res.end());
		string na=res;
		
		x=a,y=c,z=b;
		s=x,s2=y;
		reverse(s.begin(),s.end());
		reverse(s2.begin(),s2.end());
		res.clear();t=0;
		for(int i=0;i<s.size()||i<s2.size()||t;++i){
			if(i<s.size())t+=s[i]-'0';
			if(i<s2.size())t+=s2[i]-'0';
			res.push_back(t%10+'0');
			t/=10;
		}
		reverse(res.begin(),res.end());
		s=res;
		reverse(s.begin(),s.end());
		res.clear();t=0;
		for(int i=0;i<s.size()||t;++i){
			if(i<s.size())t+=(s[i]-'0')*k;
			res.push_back(t%10+'0');
			t/=10;
		}
		reverse(res.begin(),res.end());
		s=res;
		s2=z;
		reverse(s.begin(),s.end());
		reverse(s2.begin(),s2.end());
		res.clear();t=0;
		for(int i=0;i<s.size();++i){
			t=s[i]-'0'-t;
			if(i<s2.size())t-=s2[i]-'0';
			res.push_back((t+10)%10+'0');
			t=t<0;
		}
		while(res.size()>1&&res.back()=='0')res.pop_back();
		reverse(res.begin(),res.end());
		string nb=res;
		q.emplace(b,c,na);
		q.emplace(a,c,nb);
	}
	return 0;
}
```
