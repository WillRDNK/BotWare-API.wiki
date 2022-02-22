# Documentação das Classes criadas!

***

### Bot

```javascript
    async newBrowser(){
        const browser = await launch( {headless:true, ignoreHTTPSErrors: true}  );
        return browser
    }
```
```javascript

    async newPage(){
        const browser = await this.newBrowser();
        const page = await browser.newPage();
        return page
    }
```
```javascript

    async goTo(url){
        const page = await this.newPage()
        const sla = await page.goto(url,{timeout:10000});
        return sla
    }
```
```javascript

    async exit(){
        const browser = await this.newBrowser()
        const exit = await browser.close()
        return exit
    }

```
