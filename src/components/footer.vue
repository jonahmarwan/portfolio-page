
<template>
    <footer>
        <div style="display: flex; height: 100%">
            <div>
                <p>Made with ❤️ by Me</p>
                <span style="position: fixed; bottom: 0; padding-bottom: 1rem;">© 2026 Gionnone & Co. All Rights Reserved.</span>
            </div>
            <div style="position: fixed; right: 0; margin-right: 4rem;">
                <p><a href="https://buymeacoffee.com/jonahmarw">BuyMeACoffee</a></p>
                <p><a href="https://github.com/jonahmarwan">Github</a></p>
                <p><a href="https://instagram.com/jonahmarw">Instagram</a></p> 
            </div>
        </div>
    </footer>
</template>

<style>
    footer {
        position: fixed;
        bottom: 0;
        left: 0;
        color: white;
        padding-top: 1rem;
        padding-left: 1rem;
        width: 100%;
        height: 15%;
        background: linear-gradient(90deg, rgba(17, 17, 17, 1) 0%, rgba(21, 21, 21, 1) 42%, rgba(34, 34, 34, 1) 100%);
    }

    @media (max-width: 900px) {
        footer {
            z-index: 20;
            height: 96px;
            padding: 10px 1rem;
            font-size: 0.75rem;
        }

        footer div {
            height: auto !important;
        }

        footer span {
            position: static !important;
            display: block;
            padding-bottom: 0 !important;
            margin-top: 4px;
        }

        footer div[style*="position: fixed"] {
            position: absolute !important;
            right: 1rem !important;
            margin-right: 0 !important;
            text-align: right;
        }
    }
</style>
