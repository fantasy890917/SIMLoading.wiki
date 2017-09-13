1. PhoneApp.java 启动

`@Override`
    `public void onCreate() {`
        `if (UserHandle.myUserId() == 0) {`
            `// We are running as the primary user, so should bring up the`
            `// global phone state.`
            `mPhoneGlobals = new PhoneGlobals(this);`
            `mPhoneGlobals.onCreate();`

            `mTelephonyGlobals = new TelephonyGlobals(this);`
            `mTelephonyGlobals.onCreate();`
        `}`
    `}`

