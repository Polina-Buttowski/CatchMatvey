Использовалась нейросеть в коде для медиа 900px, 768px, 769:
@media screen and (max-width: 900px) {
    .Black-block,
    .Second-block,
    .Third-block,
    .Fourth-block {
        padding-left: 30px;
        padding-right: 30px;
    }

    .block2-row {
        grid-template-columns: repeat(2, 1fr);
        gap: 15px;
    }

    .header-nav {
        gap: 12px;
    }

    .btn-client,
    .btn-login {
        padding: 12px 18px;
        font-size: 14px;
    }

    .second-choice p {
        font-size: 24px;
    }
}

@media (max-width: 768px) {
    .block2-row {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}

@media (min-width: 769px) {
    .block2-row {
        grid-template-columns: repeat(4, minmax(0, 1fr));
    }
}
