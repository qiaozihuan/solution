## 题解

蒟蒻的第一篇题解，可能写的不是很详细，不懂的可以私信问我。

看到题目，让我们把关注点放到说明提示。一共有六个子任务，所以这题要分六种情况讨论。

设 $|T|=l$。

我们可以按子任务分类。

---

### $1$.子任务 $1$：$l=1$。

此时 $T$ 只能是 $0$ 或 $1$，代码如下。

```
void func1(){ // (0/1)
	int ans=0;
	for(int i=0;i<n;i++)
		if(s[i]==t[0]){
			cout<<-1;
			return;
		}
	cout<<0;
	return;
}
```

---

### $2$.子任务 $2–3$：$l=2$。

此时 $T$ 只能是 $00$、$01$、$10$、$11$，代码如下。

```
void fan(){
	for(int i=0;i<n;i++)
		s[i]=(s[i]=='0'?'1':'0');
	for(int i=0;i<t.size();i++)
		t[i]=(t[i]=='0'?'1':'0');
}

void func2(){ // (01/10)
	int ans=0;
	for(int i=0;i<n-1;i++)
		if(s[i]==t[0] && s[i+1]==t[1])
			ans=ans+1;
	cout<<ans;
	return;
}

void func3(){ // (00/11)
	int ans=0;
	int l=0;
	if(t=="11") fan(); // s和t同时0/1翻转后结果不变
	for(int i=0;i<n;i++)
		if(s[i]=='0')
			ans=ans+1;
		else l=l+1;
	if(ans-l>1){
		cout<<-1;
		return;
	}
	ans=0;
	for(int i=0;i<n-1;i++)
		if(s[i]==t[0] && s[i+1]==t[1])
			ans=ans+1;
	cout<<ans;
	return;
}
```

---

### $3$.子任务 $4–6$：$l=3$。

此时 $T$ 可能为 $010$、$101$、$001$、$011$、$110$、$100$、$000$、$111$，代码如下。

```
void func4(){ // (010/101)
	int ans=0;
	for(int i=0;i<n-2;i++)
		if(s[i]==t[0] && s[i+1]==t[1] && s[i+2]==t[2])
			ans=ans+1;
	cout<<(ans+1)/2;
	return;
}

void func5(){ // (001/110)
	int ans=0;
	for(int i=0;i<n-2;i++)
		if(s[i]==t[0] && s[i+1]==t[1] && s[i+2]==t[2])
			ans=ans+1;
	cout<<ans;
	return;
}

void func6(){ // (000/111)
	int ans=0;
	if(t=="111") fan(); // 子任务2-3已实现
	int x=0,y=0,k=0,cnt=0;
	for(int i=0;i<n;i++){
		if(s[i]=='0') x=x+1;
		if(s[i]=='1') y=y+1;
	}
	if((y+1)*2<x){
		cout<<-1;
		return;
	}
	s=(string)("1"+s+"1");
	n=s.size();
	for(int i=1;i<=n-1;i++){
		if(s[i]=='0') cnt++;
		else if(s[i]=='1'){
			if(cnt==0) k++;
			cnt=0;
		}
	}
	for(int i=0;i<=n-1;i++){
		if(s[i]=='0') cnt++;
		else if(s[i]=='1'){
			if(cnt>2){
				cnt=cnt-2;
				int l=min(cnt/2,k);
				k=k-l;
				cnt=cnt-l*2;
				ans=ans+l+cnt;
			}
			cnt=0;
		}
	}
	cout<<ans;
	return;
}
```

---

最后附上主函数。

```
cin>>s>>t;
n=s.size();
m=t.size();
if(m==1) func1();
else if(m==2){
	if(t[0]!=t[1])
		func2();
	if(t[0]==t[1])
		func3();
}
else if(m==3){
	if(t[0]==t[2] && t[0]!=t[1])
		func4();
	else if(t[0]!=t[1] || t[0]!=t[2] || t[1]!=t[2])
		func5();
	else func6();
}
return 0;
```
完结撒花。
